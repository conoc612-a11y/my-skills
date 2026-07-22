# my-skills

내가 매번 AI에게 반복해서 시키던 일을 **스킬**로 외워 둔 저장소.
다른 대화에서도 한마디로 꺼내 쓰기 위해 GitHub에 올려 둔다.

---

## 📌 supabase-setup — 왜 만들었나

**불편(Before).**
Supabase로 앱을 만들 때마다 "표는 만들었는데 데이터가 안 나온다"에 빠졌다.
원인은 매번 똑같았다:
- RLS를 켜고 **정책 넣는 걸 빼먹어서** 오류도 없이 0건만 나오거나,
- 2026년부터는 테이블 자동 노출이 꺼져 있어 **42501 오류**가 났다.

그때마다 같은 설명을 AI에게 다시 하고, 같은 SQL을 다시 찾아 붙여넣었다.

**해결(After).**
"테이블을 만들 때 = 표 + RLS + 정책을 **항상 한 세트로**" 라는 규칙을 스킬로 박아뒀다.
이제 한마디면 끝난다:

> "supabase-setup 스킬 써서 `content` 컬럼으로 `messages` 테이블 만들어줘"

→ AI가 `create table` + `enable row level security` + 접근 정책까지 **빠짐없이** 만들어 준다.
RLS 빼먹는 실수와 42501 삽질이 사라졌다.

---

## 사용법
1. Claude Code에서 이 저장소를 열거나, `.claude/skills/supabase-setup/` 폴더를
   내 프로젝트의 `.claude/skills/`에 복사한다. (스킬을 처음 넣으면 도구를 한 번 재시작)
2. 다른 대화에서 한마디로 발동:
   > "supabase-setup 스킬로 `<컬럼들>` 넣은 `<테이블>` 만들어줘"

## 폴더 구조
```
my-skills/
└── .claude/
    └── skills/
        └── supabase-setup/
            └── SKILL.md
```
