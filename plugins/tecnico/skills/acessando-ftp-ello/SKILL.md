---
name: acessando-ftp-ello
description: Utilizar quando precisar baixar arquivos do ftp da Ello Tecnologia (ftp.ellotecnologia.com)
effort: low
model: haiku
---

# Baixando arquivos

Exemplo:

```
curl -LO -u %FTP_USER%:%FTP_PASSWORD% https://ftp.ellotecnologia.com/Clayton/busybox.exe
```