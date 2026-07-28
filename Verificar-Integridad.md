# 🔐 Verificar la integridad del binario

**🌐 Idioma:** Español · [English](EN-Verify-Integrity)

Cada release publica un fichero [`SHA256SUMS.txt`](https://github.com/FerMdez/K8Dash/releases)
con la suma de comprobación **SHA-256** de los tres binarios (`k8dash`, `k8dash-amd64` y
`k8dash-arm64`). Está disponible tanto en la raíz del repositorio público como entre los
*assets* de cada release.

Verificar el checksum tras la descarga garantiza que el binario **no ha sido alterado** ni se
corrompió durante la transferencia.

---

## Formato del fichero

El contenido tiene el formato estándar de `sha256sum` (una línea por binario):

```text
<hash>  k8dash
<hash>  k8dash-amd64
<hash>  k8dash-arm64
```

Descarga el binario que necesites **y** el fichero `SHA256SUMS.txt` en el **mismo directorio**,
y a continuación compara la suma según tu sistema operativo.

---

## 🐧 Linux

`sha256sum` viene incluido en `coreutils`. Verifica solo las entradas cuyos ficheros estén
presentes:

```bash
sha256sum --ignore-missing -c SHA256SUMS.txt
# Salida esperada:  k8dash-amd64: OK
```

O calcula el hash de un binario concreto y compáralo manualmente:

```bash
sha256sum k8dash-amd64
```

---

## 🍏 macOS

macOS no trae `sha256sum`, pero sí `shasum` (con el algoritmo `-a 256`):

```bash
# Verifica contra el fichero de sumas
shasum -a 256 --ignore-missing -c SHA256SUMS.txt

# O calcula el hash de un binario concreto
shasum -a 256 k8dash-amd64
```

> Alternativamente: `openssl dgst -sha256 k8dash-amd64`.

---

## 🪟 Windows (PowerShell)

Usa el cmdlet `Get-FileHash` y compara el resultado con la línea correspondiente de
`SHA256SUMS.txt`:

```powershell
# Calcula el SHA-256 del binario
Get-FileHash .\k8dash-amd64 -Algorithm SHA256

# Comparación automática frente al valor esperado del fichero de sumas.
# Sustituye el nombre del binario según el que hayas descargado:
$file = 'k8dash-amd64'
$expected = (Select-String -Path .\SHA256SUMS.txt -Pattern "\s$file$").Line.Split(' ')[0]
$actual   = (Get-FileHash .\$file -Algorithm SHA256).Hash.ToLower()
if ($actual -eq $expected) { "OK: $file coincide" } else { "ERROR: $file NO coincide" }
```

---

> ⚠️ Si el resultado **no coincide**, **no ejecutes el binario**: vuelve a descargarlo desde
> la [página oficial de releases](https://github.com/FerMdez/K8Dash/releases).
