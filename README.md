# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

| | |
|---|---|
| Овог нэр | `Б. Намуундарь` |
| Оюутны код | `b232270037` |
| Ажилласан хэлбэр | Ганцаараа (нөөц хувилбар) |

**Орчин** (`results/versions.txt`):

```
openjdk version "17.0.17" 2025-10-21
OpenJDK Runtime Environment Homebrew (build 17.0.17+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.17+0, mixed mode, sharing)
Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
Maven home: /opt/homebrew/Cellar/maven/3.9.12/libexec
Java version: 17.0.17, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.17/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "15.6", arch: "aarch64", family: "mac"
```

### Удирдамжаас ялгаатай зүйлс

- **Репоны нэр** `lab15-sqat` биш `chanriin_batalgaa_lab15`.
- **PR-ын дугаар нэгээр шилжсэн.** Хэсэг 1-ийн `results/`-ийг тусдаа PR-аар оруулсан тул:

  | Удирдамжид | Энэ репод |
  |---|---|
  | — (Хэсэг 1-ийн нотолгоо) | [PR #1](https://github.com/nmndari/chanriin_batalgaa_lab15/pull/1) |
  | PR #1 — multiply, divide | [PR #2](https://github.com/nmndari/chanriin_batalgaa_lab15/pull/2) |
  | PR #2 — percent, улаан CI | [PR #3](https://github.com/nmndari/chanriin_batalgaa_lab15/pull/3) |
  | PR #3 — docs: report | PR #4 (энэ README) |

- **Локал Maven:** ажлын Maven mirror энэ сүлжээнээс хүрэхгүй байсан тул локал ажиллуулалтыг `mvn -s ~/.m2/settings-study.xml -B verify` (Maven Central) командаар хийсэн. Гаралт, хаалганууд нь `mvn -B verify`-тэй ижил.

---

## Хэсэг 1: Репо + хамгаалагдсан main

- Анхны commit: `cf679d7 chore: starter project with CI gates`, `main` дээрх CI [ногоон](https://github.com/nmndari/chanriin_batalgaa_lab15/actions/runs/49800660503).
- Алхам 1-ийн локал шалгалт (`results/mvn-verify-start.txt`): `You have 0 Checkstyle violations`, `Tests run: 4`, `All coverage checks have been met`, `BUILD SUCCESS`.

### Ruleset-ийн тохиргоо

Settings → Rules → Rulesets → **project-main**:

| Тохиргоо | Утга |
|---|---|
| Enforcement status | **Active** |
| Bypass list | **Хоосон** |
| Target branches | `main` (default branch) |
| Restrict deletions | ☑ |
| Block force pushes | ☑ |
| Require a pull request before merging | ☑, Required approvals: **0** (ганцаараа тул) |
| Require status checks to pass | ☑, шаардлагатай check: **`build`** (GitHub Actions) |
| Require branches to be up to date before merging | ☑ |

GitHub API (`GET /repos/nmndari/chanriin_batalgaa_lab15/rules/branches/main`)-аар шалгахад `main` дээр `deletion`, `non_fast_forward`, `pull_request` (`required_approving_review_count: 0`), `required_status_checks` (`strict: true`, `context: "build"`) дүрмүүд идэвхтэй байсан.

### Шууд push-ийн татгалзал (`results/direct-push-rejected.txt`)

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/nmndari/chanriin_batalgaa_lab15.git'
```

Дараа нь `git reset --hard origin/main`-ээр локал commit-ыг буцааж, `results/`-ийг [PR #1](https://github.com/nmndari/chanriin_batalgaa_lab15/pull/1)-ээр оруулсан.

---

## Хэсэг 2–3: multiply, divide + review — [PR #2](https://github.com/nmndari/chanriin_batalgaa_lab15/pull/2)

**Өөрчлөлт:** `multiply(a, b)`, `divide(a, b)` (`b == 0` → `IllegalArgumentException("0-д хуваах боломжгүй")`) болон 8 тест: multiply-д эерэг, 0, сөрөг; divide-д энгийн, `divide(-7, 2) == -3`, BVA-аар хуваагч 1 ба -1, `assertThrows`-оор 0-д хуваах, int-ийн хязгаарын утгууд.

| Commit | Агуулга | CI |
|---|---|---|
| `5f879b3` | feat: multiply and divide with tests (11 тест) | ✅ |
| `2b87865` | docs: add AI review output (`review-ai.md`) | ✅ |
| `834578e` | fix: review-ийн засвар (12 тест) | ✅ |

Merge: **Squash and merge** → `main` дээр `8e560d5`. Локал лог: `results/mvn-verify-pr1.txt` (`0 Checkstyle violations`, `Tests run: 12`, `All coverage checks have been met`).

### Review-ийн олдворууд

Ганцаараа тул PR-аа «өөр хүний нүдээр» дахин уншиж inline сэтгэгдэл бичсэн, мөн diff-ийг AI (Codex)-д review хийлгэж гаралтыг [`review-ai.md`](review-ai.md)-д хадгалсан.

| # | Олдвор | Эх сурвалж | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|---|---|
| 1 | `Calculator.java:7` — класс тайлбарт «PR #1-ээр multiply, divide-ыг нэмнэ» гэсэн бичиг merge-ийн дараа хуучирна | Өөрийн review | 3. Уншигдах байдал | **Зассан** (`834578e`): «add, subtract, multiply, divide үйлдлүүдтэй; overflow-д wrap хийнэ» |
| 2 | `divideByOneAndMinusOne` — нэг тестэд 2 `assertEquals`; эхнийх унавал хоёр дахь нь шалгагдахгүй | Өөрийн review | 2. Тестүүд | **Зассан** (`834578e`): `assertAll` |
| 3 | `multiply`, `divide` int overflow-ийг чимээгүй wrap хийнэ (`MAX * 2 = -2`, `MIN / -1 = MIN`) | Codex | 1. Зөв байдал | **Няцаасан:** `add`, `subtract` ч мөн адил wrap хийдэг; зөвхөн multiply-д `multiplyExact` хэрэглэвэл класс доторх зан төлөв зөрнө; шаардлага зөвхөн `b == 0`. Бодлогыг тайлбар ба тестээр баримтжуулсан |
| 4 | Тестүүдэд `Integer.MAX_VALUE` / `MIN_VALUE` хязгаарын утга алга | Codex | 2. Тестүүд | **Зассан** (`834578e`): `intBoundaryValues` тест |
| 5 | Maven-ий бүрэн лог (582 мөр) PR-ыг 200 мөрөөс том болгож байна | Codex | 6. Процесс | **Няцаасан:** лог нь удирдамжийн шаардсан текст нотолгоо, review хийх код биш; кодын өөрчлөлт ~62 мөр |

Тэмдэглэл: review 22:04-д илгээгдсэн, PR 21:18-д нээгдсэн — завсарлага удирдамжийн 1 цагаас бага (46 мин) байсан.

---

## Хэсэг 4: Улаан CI-ийг зориуд үзэх — [PR #3](https://github.com/nmndari/chanriin_batalgaa_lab15/pull/3)

| Commit | Агуулга | CI | Унасан хаалга | Локал лог |
|---|---|---|---|---|
| `b025521` | feat: percent (deliberately bad) | ❌ | Checkstyle | `results/pr2-1-checkstyle.txt` |
| `c684770` | style: fix percentOf naming, braces and spacing | ❌ | JaCoCo | `results/pr2-2-coverage.txt` |
| `3166a9d` | test: add percentOf tests incl. b == 0 branch | ✅ | — | `results/pr2-3-green.txt` |

**1-р commit — Checkstyle** (`results/pr2-1-checkstyle.txt`):

```
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[34,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[35,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[36,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations.
```

**2-р commit — JaCoCo** (`results/pr2-2-coverage.txt`):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

`percentOf`-ийн 3 мөр (`if`, `return 0`, `return a * 100.0 / b`) тестгүй тул `Calculator`-ийн 10 мөрөөс 7 нь л хамрагдсан → 0.70.

**3-р commit — ногоон** (`results/pr2-3-green.txt`): `percentOfBasic`, `percentOfFraction`, `percentOfZeroDivisorReturnsZero` (`b == 0` салаа) тестүүд нэмсний дараа:

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

CI улаан байх үед PR-ын **Merge** товч түгжигдсэн байсан (ruleset-ийн `build` шаардлага). Review: `percentOf:37` дээр «b == 0 үед 0 буцаах нь divide-ын exception бодлоготой зөрүүтэй» гэсэн асуулт (5. Дизайн) — **няцаасан:** удирдамжийн тодорхойлолтоор 0 буцаана, `percentOfZeroDivisorReturnsZero` тест баталгаажуулсан. Merge: **Squash and merge** → `c4493b4` (squash нь PR-ын гарчгийг авсан тул `main` дээрх нэр «feat: percent (deliberately bad) (#3)» боловч код нь засагдсан хувилбар).

### Яагаад эхний логт JaCoCo гараагүй вэ (Maven lifecycle)

`pom.xml`-д `maven-checkstyle-plugin:check` нь **`validate`** үе шатанд, `jacoco-maven-plugin:check` нь **`verify`** үе шатанд холбогдсон. `mvn verify` нь default lifecycle-ийн үе шатуудыг дарааллаар нь ажиллуулдаг: `validate → compile → test → package → verify`. Аль нэг үе шат унавал Maven тэнд зогсож, дараагийн үе шатууд огт ажиллахгүй. 1-р commit-д Checkstyle хамгийн эхний `validate` үе шатанд унасан тул тест (`test`) болон хамралтын шалгалт (`verify`) хүртэл хүрээгүй — тиймээс логт JaCoCo-гийн мөр байхгүй. Хэв маягийг зассаны дараа л `validate`, `test` давж, `verify` дээр JaCoCo ажиллаж 0.70-ийг илрүүлсэн.

---

## Дүгнэлт

Review нь CI-ийн барьж чадахгүй утга, дизайны асуудлуудыг олсон: класс тайлбар merge-ийн дараа хуучирч буруу мэдээлэл өгөх байсан, нэг тестэд хоёр assert байсан, `divide` exception шидэж `percentOf` 0 буцаадаг бодлогын зөрүү — эдгээр бүгд CI дээр ногоон байсан. Эсрэгээр CI нь хүний нүдээр алгасах механик алдааг тодорхой мөр, баганатайгаар барьсан: 6 хэв маягийн зөрчил, мөн хамралт 0.70 болж буурсныг хүн diff уншиж тооцоолох боломжгүй. Хоёр хаалгыг тус тусад нь эвдэхэд Maven-ий lifecycle-ийн дараалал илт харагдсан — Checkstyle унахад JaCoCo огт ажиллаагүй. «Жижиг PR, түргэн эргэлт» зарчим батлагдсан: PR #2-ын кодын өөрчлөлт ~62 мөр байсан тул review-д олдвор бүрийг тодорхой мөр дээр нь бичих боломжтой байсан, CI push бүрт 13–36 секундэд хариу өгсөн. Харин 582 мөр лог PR-ыг томруулж, AI review ч үүнийг тэмдэглэсэн нь нотолгооны файлыг кодоос тусад нь бодох хэрэгтэйг харуулсан. AI review нь хязгаарын утгын тестийн цоорхойг олсон ч зарим саналыг (overflow) төслийн шаардлагатай тулгаж няцаах шаардлагатай байсан. Курсын төслүүддээ хамгаалагдсан `main`, шаардлагатай `build` check, жижиг PR-ын урсгалыг хэрэглэнэ — тохируулахад хэдхэн минут зарцуулсан ч шууд push болон улаан CI-тай merge-ийг бүрэн хаадаг.

## AI ашиглалт

- **Codex** — PR #2-ын AI review ([`review-ai.md`](review-ai.md)); олдвор бүрийн шийдвэрийг PR дээр сэтгэгдлээр баримтжуулсан.
- **Claude Code** — Хэсэг 2, 4-ийн код ба тест, PR тайлбар, review сэтгэгдлийн ноорог болон энэ тайлангийн ноорогт тусалсан. Сэтгэгдэл, тайланг би уншиж, шалгаж нийтэлсэн.

---

## Төслийн тухай

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI.

### CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), зөрчил байвал шууд улаан
2. **Surefire** — нэгжийн тестүүд, нэг ч тест унавал улаан
3. **JaCoCo** — шугамын хамралт **80%-иас доош** бол улаан

### Локал ажиллуулах

```bash
mvn verify
```

### Ажлын урсгал

Шууд `main`-д push хийхгүй! Feature branch -> PR -> review -> CI ногоон -> merge.
Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

### Review

PR бүрийг `review-checklist.md`-ээр шалгана.
