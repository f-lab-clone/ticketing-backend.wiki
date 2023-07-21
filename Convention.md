# Branch Rule

```text
feat/<issue-num>-<summary>

# Example
feat/1-init-project
feat/2-implement-performance
```

Only Allow `Squash Merge` to Main Branch
- reference [뱅크샐러드: 하루에 1000번 배포하는 조직 되기](https://blog.banksalad.com/tech/become-an-organization-that-deploys-1000-times-a-day/)
- 해당 레퍼런스가 경험했던 많은 문제점을 해결한다고 느끼기에 선택했습니다.


## Branch Strategy
<img src="https://github.com/f-lab-clone/ticketing-service/assets/41976906/4694b400-e58b-4264-9fc9-a9b0c4cea3bf" width="1000" height="300">

- master => main
- feature => feat

# Commit Message
Issue: [CI: commit message convention #14](https://github.com/f-lab-clone/ticketing-service/issues/14)

[Git actions](https://github.com/f-lab-clone/ticketing-service/blob/main/.github/workflows/commit-msg-check.yml)와 [Local Git Hook](https://github.com/f-lab-clone/ticketing-service/blob/main/.github/hooks/prepare-commit-msg)을 통해 CI 진행

```text
# <type>: <subject>
##### Subject 50 characters ################# -> |

# Body Message
######## Body 72 characters ####################################### -> |

# Issue Tracker Number or URL

# --- COMMIT END ---
# Type can be
#   feat    : new feature
#   fix     : bug fix
#   refactor: refactoring production code
#   style   : formatting, missing semi colons, etc; no code change
#   docs    : changes to documentation
#   test    : adding or refactoring tests
#             no productin code change
#   chore   : updating grunt tasks etc
#             no production code change
```
> [템플릿](https://github.com/f-lab-clone/ticketing-service/blob/main/commit-msg-template.txt)


# Code: ktlint
Issue: [CI: 코드 컨벤션 체크 #6](https://github.com/f-lab-clone/ticketing-service/issues/6)

[Git actions](https://github.com/f-lab-clone/ticketing-service/blob/main/.github/workflows/gradle-build-test-lint.yml#L24)와 [Local Git Hook](https://github.com/f-lab-clone/ticketing-service/blob/main/.github/hooks/pre-commit)을 통해 CI 진행

```
root = true

[*]
charset=utf-8
end_of_line=lf
indent_style=space
indent_size=4
insert_final_newline=true
disabled_rules=no-wildcard-imports,import-ordering,comment-spacing

[*.{kt,kts}]
ktlint_code_style = ktlint_official
```
> [.editconfig](https://github.com/f-lab-clone/ticketing-service/blob/main/.editconfig)

# Application Level Decision

## Naming Rule
`camelCase` 를 기본적으로 사용하며 상수와 열거형(Enum)을 정의할 때는 대문자를 사용한다.

## Datetime Format Rule
`java.time.LocalDatetime` 을 기본적으로 사용하며 문자열로 변환시 포맷은 ISO8601 형식을 따르고 마이크로세컨드 단위까지 표시한다.

플랫폼이 글로벌 서비스이지 않기 때문에 UTC 등 타임존 설정은 하지 않고 모든 시간은 KST 타임존으로 간주 한다.

```Kotlin
val FORMATTER = "yyyy-MM-dd'T'HH:mm:ss.SSSSSS".let { DateTimeFormatter.ofPattern(it) }
// LocalDatetime to String
localDateTimeString = FORMATTER.format(localDateTimeObj) 
// String to LocalDatetime
localDateTimeObj = FORMATTER.parse(localDateTimeString)
```

## (De)Serializer
기본적으로 모든 통신은 json 형식으로 이루어지며 [Gson](https://github.com/google/gson)을 사용한다.
> 코틀린에서 json (de)serializer은 kotlinx(jetbrains)와 gson(google)이 대표적으로 사용된다. Jetbrains사에서 만든 kotlinx를 채택하지 않은 이유는 1. `data class`로 정의한 dto 객체에 `@serializable` 이라는 어노테이션을 선언해야 하며 2. `kotlinx.LocalDateTime` 객체가 따로 존재하여 `java.time.LocalDateTime` 로 컨버팅시 필요없는 보일러 플레이트 코드가 발생하여 직관적인 Gson을 사용하기로 했습니다.
