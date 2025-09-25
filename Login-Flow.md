`sequenceDiagram`
    `participant User as 사용자`
    `participant App as Android App`
    `participant Google as Google OAuth`
    `participant Django as Django Server`
    `participant DB as Database`

    `Note over User, DB: 1. 초기 로그인 프로세스`

    `User->>App: "구글로 로그인" 버튼 클릭`
    `App->>Google: Google Sign-In 요청`
    `Google->>User: 구글 로그인 화면 표시`
    `User->>Google: 구글 계정으로 로그인`
    `Google->>App: ID Token 반환`
    
    `Note over App, Django: 2. 서버 인증 프로세스`
    
    `App->>Django: POST /auth/google/<br/>{ "id_token": "eyJ..." }`
    `Django->>Google: ID Token 검증 요청`
    `Google->>Django: 토큰 유효성 + 사용자 정보 반환`
    `Django->>DB: 사용자 조회/생성`
    
    `alt 신규 사용자`
        `DB->>Django: 새 사용자 생성됨`
        `Django->>App: { "access_token": "...", "refresh_token": "...", "is_new_user": true }`
        `App->>User: 온보딩 화면으로 이동`
    `else 기존 사용자`
        `DB->>Django: 기존 사용자 반환`
        `Django->>App: { "access_token": "...", "refresh_token": "...", "is_new_user": false }`
        `App->>User: 메인 화면으로 이동`
    `end`

    `Note over App, Django: 3. 이후 API 호출 (예: 프로필 조회)`
    
    `User->>App: 프로필 화면 요청`
    `App->>Django: GET /user/profile/<br/>Authorization: Bearer {access_token}`
    `Django->>Django: JWT 토큰 검증`
    `Django->>DB: 사용자 정보 조회`
    `DB->>Django: 사용자 데이터 반환`
    `Django->>App: 사용자 프로필 데이터`
    `App->>User: 프로필 화면 표시`

    `Note over App, Django: 4. 토큰 만료 시 갱신`
    
    `App->>Django: API 호출 (토큰 만료됨)`
    `Django->>App: 401 Unauthorized`
    `App->>Django: POST /auth/refresh/<br/>{ "refresh_token": "..." }`
    `Django->>App: 새 access_token 반환`
    `App->>Django: 원래 API 재호출 (새 토큰으로)`
    `Django->>App: 정상 응답`