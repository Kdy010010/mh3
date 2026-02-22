# 모두함께 v2 – 업그레이드 가이드

## 📁 파일 배치
```
프로젝트 루트/
├── index.js          ← 서버 메인 (교체)
├── package.json      ← 의존성
├── data/             ← 기존 데이터 유지 (삭제X)
│   ├── users.json
│   ├── bans.json
│   ├── dms.json
│   ├── follows.json
│   ├── notifications.json
│   ├── groupchats.json  ← 자동 생성됨
│   └── *.json (게시판들)
├── views/            ← EJS 템플릿 폴더
│   ├── _nav.ejs
│   ├── index.ejs
│   ├── board.ejs
│   ├── post.ejs
│   ├── profile.ejs
│   ├── user_profile.ejs
│   ├── groupchat.ejs
│   ├── admin.ejs
│   ├── admin_dms.ejs
│   ├── admin_dm_thread.ejs
│   ├── admin_groupchats.ejs
│   ├── admin_gc_thread.ejs
│   ├── login.ejs
│   ├── signup.ejs
│   ├── new.ejs
│   ├── newboard.ejs
│   ├── rules.ejs
│   └── error.ejs
└── public/
    └── style.css     ← CSS (교체)
```

## 🚀 설치 & 실행
```bash
npm install
npm start
# 개발 시: npm run dev
```

## ✨ 신규 기능
| 기능 | 설명 |
|------|------|
| 👥 단톡방 | `/groupchat` – 전체방 + 게시판별 방 |
| 🔔 실시간 알림 | 헤더 뱃지 + 토스트 팝업 |
| ⚙️ 관리 패널 | `/admin` – 유저/게시판/DM/단톡 통합 관리 |
| 👑 운영자 임명 | 운영자가 다른 운영자 임명/해임 가능 |
| 💬 DM 전체 열람 | 운영자가 모든 DM 쌍 열람 |
| 👁️ 단톡 전체 열람 | 운영자가 모든 단톡 기록 열람 |
| 🗑️ 게시물 삭제 | 작성자 본인 + 운영자 삭제 가능 |
| 🔍 검색 + 페이지네이션 | 게시판 내 검색, 15개씩 페이지 분할 |
| 👁️ 조회수 | 게시물 조회수 카운트 |
| 👍 중복 좋아요 방지 | 한 번만 좋아요/싫어요 가능 |

## 🗄️ 기존 데이터 호환
- 모든 기존 JSON 파일 구조 유지
- 새 필드(views, likedBy, dislikedBy)는 없으면 0/[]로 처리
- groupchats.json은 없으면 자동 생성
