# DB Query Plugin for Claude Code

자연어로 MySQL 데이터베이스를 조회하는 Claude Code 플러그인입니다.

## ✨ 주요 기능

- **자연어 쿼리**: "최근 가입한 유저 10명 보여줘" → SQL 자동 생성 및 실행
- **다중 환경 지원**: DEV / QA / PROD 환경별 설정 관리
- **안전한 실행**: 읽기 전용(SELECT), Full Scan 경고, 자동 LIMIT
- **유연한 출력**: 콘솔, CSV 파일, 테이블 형식 선택

---

## 📦 설치 방법

### 방법 1: 로컬 Marketplace로 설치 (개발/테스트용)

```bash
# 1. 플러그인을 원하는 위치에 복사
mkdir -p ~/claude-plugins
cp -r db-query ~/claude-plugins/

# 2. Marketplace manifest 생성
mkdir -p ~/claude-plugins/.claude-plugin
cat > ~/claude-plugins/.claude-plugin/marketplace.json << 'EOF'
{
  "name": "my-plugins",
  "owner": {
    "name": "My Plugins"
  },
  "plugins": [
    {
      "name": "db-query",
      "source": "./db-query",
      "description": "Natural language MySQL query plugin"
    }
  ]
}
EOF

# 3. Claude Code 실행
claude

# 4. Marketplace 추가
/plugin marketplace add ~/claude-plugins

# 5. 플러그인 설치
/plugin install db-query@my-plugins
```

### 방법 2: Git Repository로 설치 (팀 공유용)

```bash
# 1. GitHub에 플러그인 저장소 생성 후 push
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/your-org/db-query-plugin.git
git push -u origin main

# 2. marketplace.json 생성 (저장소 루트에)
mkdir -p .claude-plugin
cat > .claude-plugin/marketplace.json << 'EOF'
{
  "name": "your-org-plugins",
  "owner": {
    "name": "Your Organization"
  },
  "plugins": [
    {
      "name": "db-query",
      "source": ".",
      "description": "Natural language MySQL query plugin"
    }
  ]
}
EOF

# 3. Claude Code에서 설치
/plugin marketplace add your-org/db-query-plugin
/plugin install db-query@your-org-plugins
```

### 방법 3: 프로젝트별 설치 (팀 자동 배포)

프로젝트의 `.claude/settings.json`에 추가:

```json
{
  "plugins": {
    "marketplaces": ["your-org/db-query-plugin"],
    "enabled": ["db-query@your-org-plugins"]
  }
}
```

팀원이 프로젝트 폴더를 trust하면 자동으로 플러그인이 설치됩니다.

---

## ⚙️ 초기 설정

### 1. 환경 설정 생성

```bash
# Claude Code에서 실행
/db-query:init dev
```

또는 직접 설정 파일 생성:

```bash
mkdir -p ~/.claude/db-query

cat > ~/.claude/db-query/dev.config << 'EOF'
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=your_database
EOF

chmod 600 ~/.claude/db-query/dev.config
```

### 2. 스키마 캐시 생성 (선택사항)

```bash
/db-query:refresh-schema dev
```

---

## 🚀 사용법

### 명령어 목록

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `/db-query:query` | 자연어 쿼리 실행 | `/query 최근 주문 10건 보여줘` |
| `/db-query:init` | 환경 설정 생성 | `/init prod` |
| `/db-query:tables` | 테이블 목록 조회 | `/tables dev` |
| `/db-query:describe` | 테이블 구조 조회 | `/describe dev users` |
| `/db-query:refresh-schema` | 스키마 캐시 갱신 | `/refresh-schema dev` |
| `/db-query:envs` | 설정된 환경 목록 | `/envs` |

### 사용 예시

```
You: /db-query:query 오늘 가입한 유저 수 알려줘

Claude: 어떤 환경에서 조회할까요?
1. DEV  2. QA  3. PROD

You: 1

Claude: 결과 출력 방식을 선택해주세요:
1. 콘솔 출력  2. CSV 저장  3. 테이블 형식

You: 1

Claude: 
🔍 Executing on [DEV]...
+----------+
| COUNT(*) |
+----------+
|       42 |
+----------+
```

---

## 🔒 안전 기능

| 기능 | 설명 |
|------|------|
| **읽기 전용** | SELECT, SHOW, DESCRIBE, EXPLAIN만 허용 |
| **자동 LIMIT** | LIMIT 미지정 시 500 자동 추가 |
| **Full Scan 경고** | WHERE 없는 쿼리 실행 전 확인 |
| **설정 보호** | config 파일 권한 600 (owner만 읽기/쓰기) |

---

## 📁 디렉토리 구조

```
db-query/
├── .claude-plugin/
│   └── plugin.json           # 플러그인 메타데이터
├── commands/                  # 슬래시 명령어
│   ├── query.md
│   ├── init.md
│   ├── tables.md
│   ├── describe.md
│   ├── refresh-schema.md
│   └── envs.md
├── skills/
│   └── db-query/
│       ├── SKILL.md          # 자연어 처리 스킬
│       ├── scripts/
│       │   ├── db-query.sh
│       │   └── init-config.sh
│       └── references/
│           ├── query-patterns.md
│           └── safety-rules.md
└── README.md
```

---

## 🔧 설정 파일 위치

```
~/.claude/db-query/
├── dev.config              # DEV 환경 연결정보
├── qa.config               # QA 환경 연결정보
├── prod.config             # PROD 환경 연결정보
├── dev-schema.info         # DEV 스키마 캐시
├── qa-schema.info          # QA 스키마 캐시
└── prod-schema.info        # PROD 스키마 캐시
```

---

## 🐛 문제 해결

### 플러그인이 보이지 않음

```bash
# Claude Code 재시작
exit
claude
```

### 연결 실패

```bash
# MySQL 클라이언트 설치 확인
which mysql

# 연결 테스트
mysql -h <host> -P <port> -u <user> -p <database> -e "SELECT 1"
```

### 설정 파일 확인

```bash
cat ~/.claude/db-query/dev.config
```

---

## 📝 라이선스

MIT License

---

## 🤝 기여

이슈 및 PR 환영합니다!
