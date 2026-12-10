# release_2.3 CHANGELOG

## [Unreleased]

### New Features

- bump pyasn1 from 0.6.4 to 0.6.5 (fix 4 high CVE) (#472)

## v2.3.5 (2026-10-29)

### New Features

- bump pyasn1 from 0.6.3 to 0.6.4 (fix 3 high CVE-2026-59884/5/6) (#445)
- bump anyio from 3.7.1 to 4.14.2 (fix critical CVE-2026-63374) (backport #452) (#453)
- bump PyJWT from 2.13.0 to 2.15.1 (fix 3 high CVE) (#457)
- bump certifi to 2026.10.23 (fix critical GHSA-6q48-6c7w-9gw2) (#463)
- bump filelock from 3.20.1 to 4.2.4 (fix high CVE-2026-112940) (#467)

## v2.3.4 (2026-06-20)

### New Features

- bump PyJWT from 2.4.0 to 2.12.1 (fix high CVE-2026-32597) (#401)
- bump pyasn1 from 0.6.2 to 0.6.3 (fix high CVE-2026-30922) (backport #403) (#404)
- bump python-multipart to 0.0.29 (fix high CVE-2026-42561) (#412)
- bump PyJWT from 2.12.1 to 2.13.0 (fix high CVE-2026-48526) (backport #420) (#425)
- bump starlette from 0.49.1 to 1.3.1 (fix high CVE-2026-54283) (#428)
- bump fastapi from 0.120.4 to 0.133.1 (compat. starlette 1.3.1) (#429)
- add pydantic-settings for BaseSettings moved from pydantic (backport #418) (#430)
- python-multipart from 0.0.29 to 0.0.30 (fix high CVE-2026-53539) (backport #433) (#434)

### Bug Fixes

- adaptation to starlette 1 breaking change (backport #424) (#427)
- fix non annotated attributes (compatibility pydantic 2) (backport #419) (#431)

## v2.3.3 (2026-01-28)

### New Features

- bump filelock from 3.18.0 to 3.20.1 (fix moderate CVE-2025-68146) (backport #391) (#392)
- bump python-multipart to 0.0.22 (fix high CVE-2026-24486) (#396)

## v2.3.2 (2025-11-15)

### New Features

- upgrade starlette from 0.47.3 to 0.49.1 (fix high CVE-2025-62727) (#384)
- add check_delay in circus arbiter config setting (backport #381) (#382)

## v2.3.1 (2025-05-14)

- No interesting change

## v2.3.0 (2025-05-13)

### New Features

- replace aioredis by redis.asyncio (#276)
- upgrade pydantic to 1.10.14 and other packages (#277)
- upgrade fastapi, starlette, Jinja2 and python-multipart (for security reasons) (#281)
- upgrade redis from 4.2.2 to 4.4.4 (security) (#288)
- bump idna from 3.3 to 3.7 to fix CVE-2024-3651 (#292)
- add initscripts, make and crontab as dependencies (#296)
- bump Jinja2 to 3.1.4 (CVE-2024-34064) (#299)
- upgrade python-ldap from 3.4.0 to 3.4.3 (#301)
- bump certifi to 2024.7.4 (to fix CVE-2024-39689) (#306)
- bump zipp from 3.16.2 to 3.19.2 (fix CVE-2024-5569) (#308)
- upgrade typing-extensions to 3.10.0 (same as in python3_core) (#310)
- upgrade asgiref to 3.5.2 (compat shiny 1.0.0) (#311)
- feat: bump starlette from 0.36.3 to 0.40.0 to fix CVE-2024-47874
- bump typing-extensions to 4.12.2 (Python 3.13 compatibility) (#317)
- bump python-multipart from 0.0.9 to 0.0.19 (fix CVE-2024-53981)
- bump Jinja2 to 3.1.5 (CVE-2024-56201 and CVE-2024-56326)  (#321)
- bump Jinja2 to 3.1.6 (CVE-2025-27516) (#325)
- bump python-ldap from 3.4.3 to 3.4.4 (#328)
- bump h11 from 0.13.0 to 0.16.0 (fix critical CVE-2025-43859) (#331)
- add openjdk 11 for mfadmin (mfext now provides openjdk 21) (#333)

### Bug Fixes

- bump pydantic to 1.10.17 for Python 3.12.4 compatibility (#303)
- replace deprecated utcnow() by now(datetime.UTC)
- replace deprecated utcnow() by now(datetime.UTC) (#312)
- fix timedelta call (#323)


