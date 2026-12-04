[README.md](https://github.com/user-attachments/files/35871552/README.md)
# Mesa de Sons v1.0

by zeratos

Painel de sons para Windows. Adicione áudios, toque-os com atalhos e envie efeitos para o chat de voz usando o VB-CABLE. O microfone pode ser mixado junto com os efeitos.

## Código-fonte

O código fica em `src/`. Esta pasta não inclui o executável pronto nem o cabo próprio antigo.

## Requisitos

- Windows 10 ou posterior
- .NET Framework 4.8 para compilar
- VB-CABLE instalado para enviar os efeitos ao chat de voz

## Compilar

Abra o PowerShell nesta pasta e execute:

```powershell
.\Compilar.ps1
```

O executável será criado em `dist/Mesa de Sons.exe`. Para escolher outro destino:

```powershell
.\Compilar.ps1 -Destino "C:\caminho\Mesa de Sons.exe"
```

## Dados portáteis

Os áudios e ajustes são guardados em uma pasta `portable` ao lado do executável. Copie essa pasta junto com o programa para levar a biblioteca para outro local. A pasta está excluída do Git para não enviar seus sons pessoais ao repositório.

## Usar com o chat de voz

1. Na Mesa, selecione `CABLE Input` como saída e escolha seu microfone em `Seu microfone`.
2. Clique em `Conectar`.
3. No jogo, selecione `CABLE Output` como microfone e mantenha seu fone como saída de áudio.

Obtenha o VB-CABLE no [site oficial da VB-Audio](https://vb-audio.com/Cable/).
