# 🔐 Verify the binary integrity

**🌐 Language:** [Español](Verificar-Integridad) · English

Every release publishes a [`SHA256SUMS.txt`](https://github.com/FerMdez/K8Dash/releases) file
with the **SHA-256** checksum of the three binaries (`k8dash`, `k8dash-amd64` and
`k8dash-arm64`). It is available both at the root of the public repository and among the
*assets* of each release.

Verifying the checksum after downloading guarantees that the binary **has not been tampered
with** and was not corrupted during the transfer.

---

## File format

The contents use the standard `sha256sum` format (one line per binary):

```text
<hash>  k8dash
<hash>  k8dash-amd64
<hash>  k8dash-arm64
```

Download the binary you need **and** the `SHA256SUMS.txt` file into the **same directory**, then
compare the checksum according to your operating system.

---

## 🐧 Linux

`sha256sum` is included in `coreutils`. Verify only the entries whose files are present:

```bash
sha256sum --ignore-missing -c SHA256SUMS.txt
# Expected output:  k8dash-amd64: OK
```

Or compute the hash of a specific binary and compare it manually:

```bash
sha256sum k8dash-amd64
```

---

## 🍏 macOS

macOS does not ship `sha256sum`, but it does ship `shasum` (with the `-a 256` algorithm):

```bash
# Verify against the checksum file
shasum -a 256 --ignore-missing -c SHA256SUMS.txt

# Or compute the hash of a specific binary
shasum -a 256 k8dash-amd64
```

> Alternatively: `openssl dgst -sha256 k8dash-amd64`.

---

## 🪟 Windows (PowerShell)

Use the `Get-FileHash` cmdlet and compare the result with the matching line of
`SHA256SUMS.txt`:

```powershell
# Compute the SHA-256 of the binary
Get-FileHash .\k8dash-amd64 -Algorithm SHA256

# Automatic comparison against the expected value from the checksum file.
# Replace the binary name with the one you downloaded:
$file = 'k8dash-amd64'
$expected = (Select-String -Path .\SHA256SUMS.txt -Pattern "\s$file$").Line.Split(' ')[0]
$actual   = (Get-FileHash .\$file -Algorithm SHA256).Hash.ToLower()
if ($actual -eq $expected) { "OK: $file matches" } else { "ERROR: $file does NOT match" }
```

---

> ⚠️ If the result **does not match**, **do not run the binary**: download it again from the
> [official releases page](https://github.com/FerMdez/K8Dash/releases).
