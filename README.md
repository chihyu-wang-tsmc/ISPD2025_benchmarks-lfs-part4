# ISPD2025_benchmarks (第 4 / 4 部分)

原始檔 `ISPD2025_benchmarks.zip`（3,269,285,853 bytes）因超過 GitHub 單檔 100MB 限制，被切成 33 個 95MB 的分割檔（part000 ~ part032），分散在 4 個 repo：

| Repo | 分割檔 |
|---|---|
| [ISPD2025_benchmarks-lfs-part1](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part1) | part000 – part008 |
| [ISPD2025_benchmarks-lfs-part2](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part2) | part009 – part016 |
| [ISPD2025_benchmarks-lfs-part3](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part3) | part017 – part024 |
| [ISPD2025_benchmarks-lfs-part4](https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part4) | part025 – part032 |

## 還原方式

分割檔以 [Git LFS](https://git-lfs.com/) 儲存，clone 前請先安裝 Git LFS 並執行一次 `git lfs install`，否則 clone 下來的只會是一百多 bytes 的指標檔（合併出來的 zip 會是壞的，SHA-256 也對不上）。

```bash
for i in 1 2 3 4; do git clone https://github.com/chihyu-wang-tsmc/ISPD2025_benchmarks-lfs-part$i; done
cat ISPD2025_benchmarks-lfs-part*/ISPD2025_benchmarks.zip.part* > ISPD2025_benchmarks.zip
sha256sum ISPD2025_benchmarks.zip
```

Windows PowerShell：

```powershell
$out = [IO.File]::Create("$PWD\ISPD2025_benchmarks.zip")
Get-ChildItem ISPD2025_benchmarks-lfs-part*\ISPD2025_benchmarks.zip.part* | Sort-Object Name | ForEach-Object { $in = [IO.File]::OpenRead($_.FullName); $in.CopyTo($out); $in.Close() }
$out.Close()
Get-FileHash ISPD2025_benchmarks.zip -Algorithm SHA256
```

SHA-256：`42b6bb057c51fcdbb3c3ffd3549b67089fed374504643dd3e1d98c582b27508c`
