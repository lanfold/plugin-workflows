# Lanfold plugin workflows (`lanfold/plugin-workflows`) — Brief สำหรับ Claude Code

> ตอบผู้ใช้เป็นภาษาไทย · โค้ด, comment, commit, เอกสาร เป็นภาษาอังกฤษ
> Spec ของ `.lfp` และ manifest อยู่ใน core: `../lanfold/CLAUDE.md` ข้อ 9 · ถ้าขัดกัน ถือ core เป็นหลักแล้วแจ้งผู้ใช้

## หน้าที่ของ repo นี้
Reusable GitHub Actions workflows (`on: workflow_call`) ที่ plugin repo ทุกตัวเรียกใช้ เพื่อให้ build และแพ็กเหมือนกันทุก plugin โดยไม่ก๊อป CI ไปหลายที่

## Workflows
| ไฟล์ | ทำอะไร |
|---|---|
| `.github/workflows/plugin-ci.yml` | fmt, clippy `-D warnings`, test (fake mode, Linux/macOS/Windows), ตรวจ i18n key ครบ, lint `manifest.toml`, `cargo deny` · ทดสอบกับ core 2 เวอร์ชัน (release ล่าสุด + `main`) |
| `.github/workflows/plugin-release.yml` | build `lanfold-plugin-<id>` สำหรับ `x86_64`/`aarch64`/`armv7` × musl ด้วย `cargo zigbuild` → แพ็ก `<id>-<version>.lfp` (tar.zst: `manifest.toml`, `bin/<triple>/`, `ui/`, `i18n/`, `migrations/`, `README.md`, `LICENSE*`) → artifact attestation (build provenance) → แนบเข้า GitHub Release |

ตัวอย่างฝั่ง plugin repo:
```yaml
jobs:
  release:
    uses: lanfold/plugin-workflows/.github/workflows/plugin-release.yml@<commit-sha> # vX.Y.Z
    permissions:
      contents: write      # attach to release
      id-token: write      # attestation
      attestations: write
```

## กติกา
- **ไม่เซ็น `.lfp`** และไม่มี minisign key · การเซ็นทำที่ `lanfold/catalog` ซึ่งตรวจ provenance ว่ามาจาก workflow ใน repo นี้ (`signer-workflow`) และ repo ต้นทางอยู่ใน org `lanfold`
- Workflow ต้อง deterministic: version มาจาก `manifest.toml` ต้องตรงกับ git tag `v<version>` ไม่ตรง → fail · `id` ต้องตรงกับชื่อ repo `plugin-<id>` และชื่อ binary
- ตรวจ `.lfp` ก่อนอัปโหลด: มีครบทุก target, ไม่มีไฟล์นอก layout, ไม่มี symlink/path traversal (`..`, absolute path) ใน tar, ขนาดไม่เกินเพดาน
- Actions ภายในทุกตัว pin ด้วย commit SHA · `permissions` ขั้นต่ำต่อ job · `persist-credentials: false`
- ห้ามใช้ `${{ inputs.* }}` / `${{ github.event.* }}` แทรกตรงใน `run:` → ส่งผ่าน `env:` แล้วอ้างเป็นตัวแปร shell (กัน script injection)
- Release ของ repo นี้ใช้ semver tag · plugin repo pin ที่ commit SHA ของ tag · breaking change ต้อง bump major และแจ้งใน CHANGELOG
- Lint ด้วย `actionlint` (และ `zizmor`) ใน CI ของ repo นี้เอง
