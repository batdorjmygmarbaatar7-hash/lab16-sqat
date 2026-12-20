# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Овог нэр:** М. Батдорж  
**Оюутны код:** B252270136

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.9.12[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-48-generic", arch: "amd64", family: "unix"
```

## Урсгал (Git түүх)

| Алхам | Хаана | Нотолгоо |
|---|---|---|
| Starter: 8 тест ногоон, мөрийн хамралт 100%, PIT 23/31 (74%) | main `chore: starter with hidden bugs` | `results/mvn-verify-start.txt`, `results/jacoco-start.csv`, `results/pit-start.txt` |
| Branch protection (ruleset `protect-main`): PR шаардлагатай (approval 0 — ганцаарчилсан ажил), «build» status check, force push хориглосон, bypass list хоосон | GitHub ruleset | `results/ruleset.json`, `results/direct-push-rejected.txt` |
| Тест дизайн — тестээс ӨМНӨ | PR #1, commit `docs: test design (EP + BVA) before tests` | [`test-design.md`](test-design.md) |
| Спецификацийн тестүүд — УЛААН (27-оос 6 унасан) | PR #1, commit `test: spec boundary tests (red - expose bugs)` | `results/mvn-test-red.txt`, CI улаан |
| 3 алдааг тусдаа commit-оор засав (зөвхөн src/main) | PR #1, `fix(#1)`, `fix(#2)`, `fix(#3)` | `results/mvn-verify-fixed.txt`: 27/27, CI ногоон |
| PIT дахин хэмжилт | PR #2 | `results/pit-before.txt`, `results/pit-after.txt`, `results/pit-mutators.txt` |

`results/direct-push-rejected.txt`-ийн гол мөрүүд:
```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Тест дизайн

[`test-design.md`](test-design.md): basePrice-д 6 EP анги (E1–E6), finalPrice-д 6 анги (F1–F6), 8 зааг (-1/0, 5/6, 17/18, 64/65, 120/121, groupSize 0/1 ба 9/10, weekend false/true), 20 тестийн төлөвлөгөө (T1–T20). Хүлээгдэх утгыг зөвхөн Javadoc-аас тооцсон: 10000 × 120 / 100 = 12000; 12000 × 85 / 100 = 10200 (хөнгөлөлт нэмэгдлийн ДАРАА).

Тест: `basePriceAtBoundaries` (@ParameterizedTest + @CsvSource, 8 зааг), `basePriceInvalidBoundariesThrow` (-1, 121), `finalPriceBySpecification` (8 тохиолдол), `finalPriceInvalidAgeThrows`. Эхлэлийн 8 тест регресс болгон хэвээр. Нийт 27 тест.

## Алдааны хүснэгт

`results/mvn-test-red.txt`: **Tests run: 27, Failures: 6** — 6 унасан тест нь 3 өөр алдаанаас.

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | `basePrice`: `if (age <= 6)` | 0–5 нас үнэгүй, 6–17 хүүхэд 5000 | `basePriceAtBoundaries` [age=6]: `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | `basePrice`: `if (age > 65)` | 65–120 ахмад 4000 | `basePriceAtBoundaries` [age=65]: `expected: <4000> but was: <10000>` | Зааг (`>` vs `>=`) |
| 3 | `finalPrice`: `price = price + price / 20;` | weekend бол 20% нэмэгдэл | `finalPriceBySpecification`: `expected: <12000> but was: <10500>`, `<10200>`/`<8925>`, `<6000>`/`<5250>`, `<4800>`/`<4200>` | Тогтмол (20% биш 5%) |

Засвар (commit бүр зөвхөн `TicketPricing.java`, 1 мөр): `fix(#1)` `age <= 5`; `fix(#2)` `age >= 65`; `fix(#3)` `price * 120 / 100`. Дараа нь `results/mvn-verify-fixed.txt`: **Tests run: 27, Failures: 0**, `You have 0 Checkstyle violations`, `All coverage checks have been met`, BUILD SUCCESS.

## PIT (mutation testing)

| Хэмжилт | Тест | Generated | Killed | Score | Файл |
|---|---:|---:|---:|---:|---|
| Starter (алдаатай код, 8 тест) | 8 | 31 | 23 | 74% | `results/pit-start.txt` |
| PR #1-ийн дараа (засварласан код, 27 тест) — before | 27 | 31 | 31 | 100% | `results/pit-before.txt` |
| PR #2 — after | 27 | 31 | 31 | 100% | `results/pit-after.txt` |

Мутаторын задаргаа (`results/pit-mutators.txt`, бүгд KILLED): ConditionalsBoundary 7, Math 4, RemoveConditional_ORDER_IF 7, RemoveConditional_ORDER_ELSE 7, RemoveConditional_EQUAL_IF 1, RemoveConditional_EQUAL_ELSE 1, PrimitiveReturns 4.

**Яагаад PR #2-т шинэ тест нэмээгүй вэ.** PR #1-ийн дараа амьд мутант үлдээгүй (`grep SURVIVED|NO_COVERAGE` хоосон). Starter-ийн 8 амьд мутантыг PR #1-ийн зааг тестүүд аль хэдийн алсан:
- **ConditionalsBoundary** (`<=` ↔ `<`, `>` ↔ `>=`): starter-ийн тестүүд ангийн ДУНДААС (3, 12, 30, 70) утга авдаг тул заагийн 1-ийн шилжилтийг мэдэрдэггүй байсан. Одоо 5/6, 17/18, 64/65, 120/121, groupSize 9/10 бүгд хоёр талаасаа тестлэгддэг.
- **Math** (`*` ↔ `/`, `+` ↔ `-`): starter-ийн `weekendCostsMore` зөвхөн чиглэлийг (`>`) шалгадаг сул assert байсан — нэмэгдлийн хэмжээг өөрчилсөн мутант амьд үлддэг. Одоо 12000, 6000, 4800, 10200 гэсэн ЯГ утгууд шалгагдана.
- **RemoveConditional**: weekend=true/false, groupSize<10/≥10 хоёр салаа хоёулаа яг утгаар тестлэгдсэн.

Self-review-д (PR #1) асуусан "хөнгөлөлт/нэмэгдлийн дарааллыг солих" өөрчлөлтийг PIT-ийн STRONGER мутатор үүсгэдэггүй тул энэ хэмжилт хариулахгүй; T15 (10200) нь бүхэл тоон тасалдлын ялгааг харуулах тохиолдол биш тул энэ эрсдэлийг "тодруулах асуулт" болгон үлдээв.

## Review

PR #1 дээр review-checklist.md-ийн чиглэлтэй 3 inline self-review сэтгэгдэл: `TicketPricing.java:55` (1. Зөв байдал — int тасалдал), `TicketPricing.java:58` (1/2 — хөнгөлөлтийн дараалал), `TicketPricingTest.java:109` (2. Тест — үнэгүй + бүлэг + weekend = 0, groupSize-ийн дээд хязгаар).

## Дүгнэлт

Энэ даалгаварт гурван алдааг бүгдийг спецификациас гаргасан зааг утгын тест (BVA) барьсан: 6 ба 65 насны зааг хоёр off-by-one алдааг, яг утгатай `finalPrice` тестүүд 20% биш 5% гэсэн тогтмолын алдааг илрүүлсэн. Starter-ийн 8 тест бүгд ногоон, мөрийн хамралт 100% байсан ч юу ч олоогүй, учир нь тэд ангийн дундаас (3, 12, 30, 70 нас) утга авсан тул заагийн алдаа тэнд огт нөлөөлдөггүй, weekend тест нь зөвхөн "илүү үнэтэй" гэсэн чиглэлийг шалгаж хэмжээг шалгадаггүй байв. Хамралт нь мөр АЖИЛЛАСАН эсэхийг хэмждэг бол mutation score нь тест ӨӨРЧЛӨЛТИЙГ мэдэрч чадах эсэхийг хэмждэг: 100% хамралттай starter PIT-д 74% авсан нь энэ ялгааг тоогоор харуулсан. Зааг тестүүдийн дараа ижил 31 мутант бүгд үхэж 100% болсон нь сайн тест дизайн mutation score-ийг тусгайлан "хөөхгүйгээр" өсгөдгийг харуулсан. Тест дизайныг кодоос өмнө бичиж commit хийсэн нь хүлээгдэх утгыг кодоос биш спецификациас тооцоход тусалсан — эс бөгөөс 6 насанд 0 гэж кодыг хуулж бичих эрсдэлтэй байсан. Улаан тестийг эхлээд push хийж, засварыг тусдаа commit-оор оруулснаар PR-ын Checks-д улаанаас ногоон болсон түүх үлдэж, алдаа бүр аль commit-оор засагдсан нь тодорхой болсон. Branch protection нь энэ урсгалыг заавал болгосон: main руу шууд push хийх гэсэн оролдлого GH013-оор татгалзагдсан. Бодит ажилд би энэ урсгалыг шинэ функц бүрд хэрэглэнэ: эхлээд спецификациас EP/BVA хүснэгт, дараа нь улаан тест, дараа нь жижиг засварын commit, CI-д хамралтын хаалга, үе үе PIT-ээр тестийн чанарыг хэмжинэ. Мөн спецификаци тодорхойгүй зүйлийг (бүхэл тоон тасалдал, groupSize-ийн дээд хязгаар) тест бичихээсээ өмнө асуулт болгон бүртгэх нь чухал гэж ойлгосон.

## AI ашиглалт

- Лаб 15-тай нэг шөнө (хугацаа 00:00) хийсэн тул Claude (Anthropic)-аас алхам алхмаар командын заавар авсан.
- `test-design.md`-ийн EP/BVA хүснэгт ба тестийн төлөвлөгөө, `TicketPricingTest.java`-ийн нэмэлт параметрт тестүүд, ruleset үүсгэх `gh api` команд, PR #1-ийн self-review сэтгэгдлийн ноорог, энэ README-ийн ноорог Claude-ийн санал болгосноор бэлтгэгдсэн. Хүлээгдэх утга бүрийг (12000, 10200, 6000, 4800, 8500) Javadoc-тэй тулгаж шалгасан.
- Алдааны шалтгаан ба засвар (3 мөр) Claude-тай хамт тогтоосон; засвар бүрийг тусдаа commit болгож, тест улаанаас ногоон болохыг өөрийн машин дээр ажиллуулж баталсан.
- Бүх командыг өөрийн машин дээр ажиллуулж, гаралтыг `results/`-д `tee`-ээр хадгалсан; README-ийн тоо бүр тэдгээр файлаас.
