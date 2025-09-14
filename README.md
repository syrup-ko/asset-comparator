# Asset Comparator with AI Recommendation

React + FastAPI 프로젝트로, 사용자가 선택한 자산(주식, ETF, 코인, 예금)을 기간별로 비교하고, AI 기반 추천을 제공합니다.

## 기능
- 다중 자산 선택
- 기간 선택 (1개월, 3개월, 6개월, 1년)
- 수익률 비교 그래프 (Chart.js)
- AI 추천 카드형 표시 (Low Risk / High Risk)
- Tailwind CSS 기반 UI

## 설치 및 실행

### 1. Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
