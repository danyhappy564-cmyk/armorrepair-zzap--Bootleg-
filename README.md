<p align="center">
  <a href="README.md"><img alt="한국어 (현재 문서)" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%98%84%EC%9E%AC%20%EB%AC%B8%EC%84%9C-1f6feb?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/English-Read%20in%20English-6e7681?style=for-the-badge"></a>
</p>

### ⚠️ IMPORTANT NOTICE / DISCLAIMER

- **Original Author:** 파인애플애호가 (PineappleLover)
- **Original Repository:** RaidArmorRepair / MiniArmorRepairKit
- **Original Link:** https://arca.live/b/tarkovspt/179689279 (files: https://drive.google.com/drive/folders/1_ZyEmQPeDzEZioCpLmk_8d7zNYCJ2dTh?usp=sharing)
- **License:** No LICENSE file; mod metadata declares MIT
- **This Port By:** R_F (danyhappy564-cmyk) — unofficial, AI-assisted port. Not affiliated with or endorsed by the original author.

1. **Reflection & Take-Downs:** I deeply reflect on the ECOT incident. As an AI-assisted "vibe coder," I will immediately delete files if the original authors ask.
2. **No Re-Distribution:** These ported builds are unverified, temporary fixes. Please do NOT re-upload or share them anywhere else.
3. **Do Not Pester Original Authors:** Never report bugs or pester original modders regarding issues from my unofficial ports.
4. **Full Credit & Respect:** I will always credit original creators on GitHub and prioritize their decisions above all else.
5. **Support Original Creators:** Instead of using my ports, please visit the original authors' Forge pages to leave kind words or tips.

## 변경 이력

전체 변경 이력 10개는 [`changelog/`](changelog/) 폴더에 10개씩 나눠 있습니다 (번호가 클수록 최신, 최신 파일: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). 릴리즈별 요약은 [Releases](../../releases).

# 레이드 방어구 수리

레이드 중에 **J 키를 누르고 있으면** 입고 있는 방어구가 수리됩니다.

**현재 기준 SPT 5.0**

SPT 4.1을 쓰시면 [이전 판(1.9.0)](https://github.com/danyhappy564-cmyk/armorrepair-zzap--Bootleg-/releases/tag/1.9.0)을 받으십시오. 소스는 [`4.1` 브랜치](https://github.com/danyhappy564-cmyk/armorrepair-zzap--Bootleg-/tree/refs/heads/4.1)에 있습니다.

> 원작: **파인애플애호가 (PineappleLover)**, [원본 글](https://arca.live/b/tarkovspt/179689279). 이 저장소는 원작이 아니라 이식판입니다.

## 쓰는 법

1. 방어구 수리 키트를 가방, 조끼, 주머니, 보안 컨테이너, 특수 칸 중 한 곳에 넣습니다.
2. 멈춰 선 상태(서기·앉기)에서 J를 누르고 있습니다. 누르는 즉시 한 번, 그 뒤 1초마다 한 번씩 고칩니다.
3. 키를 떼면 멈춥니다. 다 고치면 알림과 완료 소리가 납니다.

- 방탄복, 조끼, 헬멧과 그 안의 방탄판을 함께 고칩니다.
- 무기 수리 키트는 쓰지 않습니다.
- 수리하는 동안 작업 동작이 나오고, 걷거나 총을 쏠 수 없습니다.
- 지력 기술이 높을수록 한 번에 더 많이 고치고 최대 내구도가 덜 깎입니다.

## 야전 수리 키트

특수 칸에 들어가는 1칸짜리 방어구 수리 키트입니다. 무게는 5kg이고, 플리마켓에서 4만 2천 루블 안팎에 팝니다. 없어도 기본 방어구 수리 키트로 똑같이 수리할 수 있습니다.

## 설정 (F12)

**1. 기본**

| 항목 | 기본 | 뜻 |
|---|---|---|
| 수리 단축키 | J | 누르고 있는 동안 수리 |
| 한 번에 고치는 양 | 30% | 그 부위 최대 내구도의 몇 %를 채울지 |
| 수리 간격 (초) | 1 | 몇 초마다 다시 고칠지 |
| 한 번에 쓰는 수리킷 양 | 20 | 꽉 채워 고칠 때 쓰는 자원. 덜 고치면 덜 씀 |
| 지력 최대일 때 추가 회복량 | 50% | 지력이 최대면 1.5배. 낮으면 비례해서 줄어듦 |
| 알림 표시 | 켜짐 | 끄면 진행도 알림도 꺼짐 |
| 상세 수리 진행도 표시 | 꺼짐 | 켜면 부위마다 고친 양을 알려 줌 |
| 수리 완료 효과음 | 켜짐 | 전부 다 고쳤을 때 한 번 |

**2. 수리 동작 · 이동**

| 항목 | 기본 | 뜻 |
|---|---|---|
| 작업 모션 종류 | 멀티툴로 작업 | `쪼그려 앉아 작업`으로 바꿀 수 있음 |
| 레거시 방식 사용 (모션 없음) | 꺼짐 | 켜면 동작 없이 선 채로 수리하고 아래 두 설정이 적용됨 |
| 레거시: 수리 중에 움직이면 | 느리게 걷기 | `움직이면 취소`, `제한 없음` |
| 레거시: 느리게 걷기 속도 | 40% | 평소 최대 걷기 속도의 몇 % |

**3. 최대내구도 마모**

| 항목 | 기본 | 뜻 |
|---|---|---|
| 수리하면 최대내구도도 줄어듦 | 켜짐 | 끄면 몇 번을 고쳐도 최대 내구도가 그대로 |
| 최대 감소량 | 40 | 지력 0으로 세라믹 판을 꽉 채워 고칠 때(%). 강철은 훨씬 덜, 유리는 더 많이 줄어듦 |
| 최소 감소량 | 5 | 지력이 최대일 때(%) |
| [고급] 두 항목 | 0.26, 1 | 재질 계산 기준값. 보통 건드릴 필요 없음 |

**4. 디버그**의 `디버그 로그`는 문제를 알려 줄 때만 켭니다. 수리 과정이 `BepInEx/LogOutput.log`에 남습니다.

## 설치

`armor-repair-2.0.0.zip`을 SPT 폴더에 풉니다.

| 부분 | 위치 | 하는 일 |
|---|---|---|
| 클라 | `BepInEx/plugins/RaidArmorRepair/` | 수리 기능 전부 |
| 서버 | `SPT_Runtime/user/mods/MiniArmorRepairKit/` | 야전 수리 키트 추가. 없어도 됨 |

## 빌드

```
dotnet build MiniArmorRepairKit/MiniArmorRepairKit.csproj -c Release
```

클라까지 함께 빌드되고 `release/armor-repair-<버전>.zip`이 만들어집니다. 게임 설치 없이 빌드됩니다.

## 원본과 다를 수 있는 곳

받은 원본에서 야전 수리 키트의 설정이 빠져 있어 이름, 설명, 가격, 무게를 새로 정했습니다. 재질별 수리 효율도 게임 값을 기준으로 채웠습니다.

## 라이선스

원본에 라이선스 파일은 없고, 모드 정보에 MIT로 적혀 있습니다.
