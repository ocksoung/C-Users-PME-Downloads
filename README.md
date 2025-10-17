# -*- coding: utf-8 -*-
import streamlit as st
import folium
from streamlit_folium import st_folium
import math, requests, itertools
from urllib.parse import quote
# 📌📌📌 streamlit-sortables 임포트 제거

# ======================================================================
# 1. 환경 설정 및 상수
# ======================================================================
st.set_page_config(page_title="동선 플래너 (최종 완성판)", layout="wide")
# 📌 주의: REST_API_KEY는 유효한 카카오 REST API 키로 대체해야 합니다.
REST_API_KEY = "0e8d0ce5d1a8bcb802f357e66480f6d1" 
KAKAO_URL = "https://dapi.kakao.com/v2/local/search/keyword.json"
OSRM_BASE = "https://router.project-osrm.org" 
NOMINATIM_URL = "https://nominatim.openstreetmap.org/search" 

TRANSPORT_SPEED = { "🚗 자동차": 40, "🚌 버스": 25, "🚶 도보": 5, "🚴 자전거": 15, }
TRANSPORT_COLOR = { "🚗 자동차": "#0d47a1", "🚌 버스": "#ef6c00", "🚶 도보": "#2e7d32", "🚴 자전거": "#6a1b9a", }
TRANSPORT_OPTIONS = list(TRANSPORT_SPEED.keys())

# ======================================================================
# 2. API 및 경로 함수 (좌표 검색 캐싱 적용)
# ======================================================================
@st.cache_data(show_spinner="위치 좌표 검색 중...") 
def geocode_place(query, mode="국내"):
    if not query.strip(): return None
    if mode == "국내":
        headers = {"Authorization": f"KakaoAK {REST_API_KEY}"}
        try:
            # 📌 타임아웃 2초는 짧으므로 6초로 조정 (네트워크 안정성)
            encoded_query = quote(query); full_url = f"{KAKAO_URL}?query={encoded_query}"
            res = requests.get(full_url, headers=headers, timeout=6); res.raise_for_status() 
            docs = res.json().get("documents", []); 
            if not docs: return None
            first = docs[0]
            return (first.get("place_name", query), float(first["y"]), float(first["x"]), first.get("address_name",""))
        except (requests.exceptions.RequestException, IndexError) as e: 
            return "API_ERROR"
    else:
        headers = {"User-Agent": "Streamlit-App-Routing"}; params = {"q": query, "format": "json", "limit": 1}
        try:
            r = requests.get(NOMINATIM_URL, params=params, headers=headers, timeout=6); r.raise_for_status()
            docs = r.json(); 
            if not docs: return None
            first = docs[0]
            return (first.get("display_name", query), float(first["lat"]), float(first["lon"]), first.get("display_name",""))
        except (requests.exceptions.RequestException, IndexError): 
            return "API_ERROR"

def search_kakao_candidates(query, limit=5):
    if not query.strip(): return []
    headers = {"Authorization": f"KakaoAK {REST_API_KEY}"}; params = {"query": query, "size":limit}
    try:
        r = requests.get(KAKAO_URL, headers=headers, params=params, timeout=6); r.raise_for_status()
        docs = r.json().get("documents",[]); return [{"name":d.get("place_name"),"address":d.get("address_name"),
                     "lat":float(d["y"]),"lon":float(d["x"])} for d in docs]
    except: return []

def osrm_distance(a,b):
    try:
        url = f"{OSRM_BASE}/route/v1/driving/{a[1]},{a[0]};{b[1]},{b[0]}"; r = requests.get(url, timeout=10); r.raise_for_status()
        return r.json()["routes"][0]["distance"]
    except: return float("inf")

def route_osrm(a,b):
    try:
        url = f"{OSRM_BASE}/route/v1/driving/{a[1]},{a[0]};{b[1]},{b[0]}"; r = requests.get(url, params={"overview":"full","geometries":"geojson"}, timeout=10); r.raise_for_status()
        route = r.json()["routes"][0]; geo = [(lat,lon) for lon,lat in route["geometry"]["coordinates"]]; dist = route.get("distance",0); return geo if geo else [a,b], dist
    except: return [a,b],0

def compute_ai_order(coords):
    n=len(coords); 
    if n<=2: return list(range(n)); 
    start,end=0,n-1; mids=list(range(1,n-1)); best,best_d=None,float("inf")
    
    # 📌📌📌 [수정] AI 최적화 로직 오류 수정: 조기 return 제거하고 루프 끝까지 검사
    if len(mids)<=5:
        for perm in itertools.permutations(mids):
            order=[start]+list(perm)+[end]; d=sum(osrm_distance(coords[order[i]],coords[order[i+1]]) for i in range(len(order)-1))
            if d<best_d: best,best_d=order,d
        
        if best:
            return best
        
    # 근사치 계산 (Nearest Neighbor)
    unvisited=set(mids); order=[start]; cur=start
    while unvisited:
        nxt=min(unvisited,key=lambda j: osrm_distance(coords[cur],coords[j])); unvisited.remove(nxt); order.append(nxt); cur=nxt
    order.append(end); return order


# -----------------------------
# 3. 세션 상태 및 UI 핸들러
# -----------------------------
def init_session_state():
    if "all_places" not in st.session_state: st.session_state["all_places"] = ["", "서울역", "강남역"] 
    if "run_complete" not in st.session_state: st.session_state["run_complete"] = False
    if "api_mode" not in st.session_state: st.session_state["api_mode"] = "국내"
    if "search_candidates" not in st.session_state: st.session_state["search_candidates"] = []
    if "active_search_index" not in st.session_state: st.session_state["active_search_index"] = -1 
    if "map_center" not in st.session_state: st.session_state["map_center"] = [37.5665, 126.9780] 
    if "map_zoom" not in st.session_state: st.session_state["map_zoom"] = 11

def add_place_handler():
    st.session_state["all_places"].insert(0, "")
    st.session_state["run_complete"] = False
    st.rerun() 

def handle_place_change(index):
    # 📌📌📌 [수정] IndexError 해결: 리스트 길이가 인덱스보다 작으면 리스트 길이를 늘려줍니다.
    if index >= len(st.session_state["all_places"]):
        st.session_state["all_places"].extend([""] * (index + 1 - len(st.session_state["all_places"])))
        
    query = st.session_state.get(f"place_input_{index}", "")
    st.session_state["all_places"][index] = query 
    
    st.session_state["search_candidates"] = [] 
    st.session_state["active_search_index"] = -1
    
    if st.session_state["api_mode"] == "국내" and query.strip():
        st.session_state["search_candidates"] = search_kakao_candidates(query, limit=5)
        st.session_state["active_search_index"] = index 

def select_candidate_and_zoom(name, index, lat, lon):
    # 📌📌📌 [수정] IndexError 해결: 리스트 길이가 인덱스보다 작으면 리스트 길이를 늘려줍니다.
    if index >= len(st.session_state["all_places"]):
         st.session_state["all_places"].extend([""] * (index + 1 - len(st.session_state["all_places"])))
        
    st.session_state["all_places"][index] = name 
    st.session_state[f"place_input_{index}"] = name 
    
    st.session_state["search_candidates"] = []
    st.session_state["active_search_index"] = -1
    
    st.session_state["map_center"] = [lat, lon]
    st.session_state["map_zoom"] = 14 
    st.session_state["run_complete"] = False
    
    st.rerun()

# 📌📌📌 [수정] 순서 변경 함수: 직접 상태 변경 후 Rerun 호출 (가장 안정적인 방식)
def move_place(index, direction):
    places = st.session_state["all_places"]
    
    if direction == 'up':
        new_index = max(0, index - 1)
    else: # down
        new_index = min(len(places) - 1, index + 1)
        
    # 항목 이동 (두 인덱스가 다를 때만 이동)
    if index != new_index:
        item = places.pop(index)
        places.insert(new_index, item)
    
    # 📌📌📌 [수정] 순서 변경 시 검색 관련 상태를 즉시 초기화
    st.session_state["search_candidates"] = [] 
    st.session_state["active_search_index"] = -1
    
    st.session_state["all_places"] = places
    st.session_state["run_complete"] = False
    st.rerun() 


# ======================================================================
# 4. 메인 실행 (Main Execution)
# ======================================================================

init_session_state()

# 📌📌📌 [수정] 지도의 상태를 세션에 저장하는 코드를 제거했습니다. (지도 움직임 로딩 최소화)
map_location = st.session_state["map_center"]
map_zoom = st.session_state["map_zoom"]

m = folium.Map(location=map_location, zoom_start=map_zoom, tiles='OpenStreetMap')

col1, col2 = st.columns([1,4]) 

with col1:
    # 📌📌📌 [수정] 스크롤 컨테이너 높이 확장
    scroll_container = st.container(height=800) 
    
    with scroll_container:
        st.markdown("## 🚦 동선 입력")
        
        # 📌📌📌 [오류 해결] 라디오 버튼의 index 비교 로직 수정
        radio_options = ("국내 (카카오)", "해외 (OSM/Nominatim)")
        
        selected_option = st.radio(
            "🗺️ 검색 API 선택", 
            radio_options, 
            index=0 if st.session_state["api_mode"] == "국내" else 1,
            key="api_mode_radio"
        )
        # st.session_state["api_mode"]에 "국내" 또는 "해외"만 저장
        st.session_state["api_mode"] = selected_option.split(" ")[0].strip()

        st.markdown("---")
        
        # --------------------------------------------------
        st.markdown("### 🗺️ 장소 목록 (입력, 수정, 삭제 및 순서 변경)")
        
        # 1. 장소 추가 버튼
        st.button("➕ 새로운 장소 추가", key="add_place_btn", on_click=add_place_handler, use_container_width=True)

        st.markdown("---")
        
        current_places = st.session_state["all_places"]
        new_places = []
        
        # 2. 입력 필드 생성 및 관리 (입력/수정/삭제/순서 변경 기능)
        for i, name in enumerate(current_places):
            
            # 📌📌📌 [수정] 컬럼 비율 조정: 겹침 방지 및 UI 정돈
            # 2 (▲), 2 (▼), 10 (입력창), 1 (❌)로 충분한 공간을 줍니다.
            cols = st.columns([2, 2, 10, 1]) 
            
            # 텍스트 입력 필드
            input_value = cols[2].text_input(f"장소 {i+1}", key=f"place_input_{i}", 
                                             value=current_places[i], label_visibility="collapsed",
                                             on_change=lambda idx=i: handle_place_change(idx))
            new_places.append(input_value)

            # 🔺 위로 이동 버튼 (맨 위 항목은 비활성화)
            if cols[0].button("▲", key=f"move_up_{i}", help="순서 위로", disabled=(i == 0),
                               on_click=move_place, args=(i, 'up')): pass

            # 🔻 아래로 이동 버튼 (맨 아래 항목은 비활성화)
            if cols[1].button("▼", key=f"move_down_{i}", help="순서 아래로", disabled=(i == len(current_places) - 1),
                               on_click=move_place, args=(i, 'down')): pass

            # ❌ 삭제 버튼
            if cols[3].button("❌", key=f"del_place_{i}", help="장소 삭제"):
                st.session_state["all_places"].pop(i)
                # 📌📌📌 [안정화] 삭제 시 모든 검색 캐시를 안전하게 비웁니다.
                try:
                    geocode_place.clear()
                except Exception:
                    pass
                    
                st.session_state["run_complete"] = False
                st.rerun()

            # 📌 검색 후보 목록 표시 로직
            if st.session_state["active_search_index"] == i and st.session_state["api_mode"] == "국내":
                if st.session_state["search_candidates"]:
                    st.markdown("##### 🔍 검색 후보 목록")
                    for j, item in enumerate(st.session_state["search_candidates"]):
                        if st.button(
                            f"{item['name']} ({item['address']})", 
                            key=f"sel_place_{i}_{j}", 
                            on_click=select_candidate_and_zoom, 
                            args=(item['name'], i, item['lat'], item['lon'])
                        ): pass
                    st.markdown("---")
        
        st.session_state["all_places"] = new_places 

        st.markdown("---")
        
        # 4. 실행 버튼 및 AI 옵션
        col_go, col_ai = st.columns(2)
        
        if col_ai.checkbox("🤖 AI 최적화", key="ai_mode"):
            pass 

        btn_run = col_go.button("🚀 길찾기 실행")


with col2:
    st.markdown("## 🗺 지도 & 결과")
    
    coords = []
    names = []
    
    valid_inputs = [p.strip() for p in st.session_state["all_places"] if p.strip()]
    current_coords = []
    current_names = []
    
    # 지도 중심 초기화 (실행 전 마커 표시)
    if not st.session_state["run_complete"]:
        
        # 지도 중심 초기화 (실행 전 마커 표시) - 로딩 문제 해결을 위해 재정의
        if st.session_state["map_center"] != [37.5665, 126.9780]:
            lat, lon = st.session_state["map_center"]
            m = folium.Map(location=[lat, lon], zoom_start=st.session_state["map_zoom"], tiles='OpenStreetMap')
        
        # 실행 전에 장소 좌표를 찾고 마커 표시
        if valid_inputs:
            for i, name in enumerate(valid_inputs):
                loc = geocode_place(name, st.session_state["api_mode"]) 
                if not loc or loc == "API_ERROR":
                    continue
                coords.append((loc[1], loc[2])) 
                names.append(loc[0]) 

            for i, (lat, lon) in enumerate(coords):
                 folium.Marker(
                    (lat, lon), tooltip=f"{i+1}. {names[i]}",
                    icon=folium.DivIcon(html=f"""<div style='background:blue; color:white; border-radius:50%;width:30px; height:30px; text-align:center; line-height:30px; font-weight:bold; font-size:12px;'>{i+1}</div>""")
                ).add_to(m)


    if btn_run or st.session_state["run_complete"]:
        st.session_state["run_complete"] = True 
        
        valid_inputs = [p.strip() for p in st.session_state["all_places"] if p.strip()]
        
        if len(valid_inputs) < 2:
            st.error("❌ 최소 두 곳의 장소를 입력해야 합니다.")
            st.session_state["run_complete"] = False
        else:
            has_error = False
            for name in valid_inputs:
                loc = geocode_place(name, st.session_state["api_mode"]) 
                if not loc or loc == "API_ERROR":
                    st.error(f"❌ '{name}' 좌표 검색 실패.")
                    has_error = True
                    break
                coords.append((loc[1], loc[2])) 
                names.append(loc[0]) 

            if not has_error and len(coords) >= 2:
                
                if st.session_state["ai_mode"] and len(coords) >= 3:
                    st.info("🤖 AI 최적의 순서를 계산 중입니다. 잠시만 기다려 주세요.")
                    order = compute_ai_order(coords) 
                    coords = [coords[i] for i in order]
                    names = [names[i] for i in order]
                
                m = folium.Map(location=coords[0], zoom_start=13, tiles='OpenStreetMap')

                per_seg = []
                total_km, total_min = 0, 0

                st.markdown("---")
                st.markdown("### 🚌 구간별 이동 수단 선택 및 요약")
                
                for i in range(len(coords)-1):
                    geo, dist = route_osrm(coords[i], coords[i+1])
                    
                    transport_mode = st.selectbox(
                        f"구간 {i+1}. **{names[i]}** → **{names[i+1]}**", TRANSPORT_OPTIONS, key=f"transport_{i}"
                    )
                    
                    km_val = round(dist / 1000, 1)
                    minutes_val = int(round(km_val / TRANSPORT_SPEED[transport_mode] * 60))
                    
                    per_seg.append({"geo": geo, "transport": transport_mode, "km": km_val, "min": minutes_val})
                    total_km += km_val; total_min += minutes_val
                    
                    st.write(f"&nbsp;&nbsp; &bull; **거리:** {km_val:.1f} km | **예상 시간:** {minutes_val}분")
                    st.markdown("---")
                        
                # 5. 마커 및 경로 선 그리기 (번호 마커 적용 - 길찾기 완료)
                for i, (lat, lon) in enumerate(coords):
                    if i == 0: color, icon_text = "green", "출발"
                    elif i == len(coords)-1: color, icon_text = "red", "도착"
                    else: 
                        color, icon_text = TRANSPORT_COLOR.get(per_seg[i-1]['transport'], 'blue'), str(i+1)
                            
                    folium.Marker(
                        (lat, lon), tooltip=f"{i+1}. {names[i]}",
                        icon=folium.DivIcon(html=f"""<div style='background:{color}; color:white; border-radius:50%;width:30px; height:30px; text-align:center; line-height:30px; font-weight:bold; font-size:12px;'>{icon_text}</div>""")
                    ).add_to(m)

                for seg in per_seg:
                    folium.PolyLine(seg["geo"], color=TRANSPORT_COLOR[seg["transport"]], weight=6, opacity=0.9).add_to(m)


                st.success(f"**🎉 총 거리: {total_km:.1f} km** | **총 예상 시간: {total_min}분**")

    # 📌📌📌 [수정] 지도를 움직여도 재실행되지 않도록 key를 사용하지 않습니다.
    st_folium(m, width="100%", height=700)
  
