# Walla YT MP3 Converter

Aplicativo para Windows que mantém uma fila de links de vídeo e salva cada um como MP3, em sequência. A conversão é feita pelo [yt-dlp](https://github.com/yt-dlp/yt-dlp) e pelo [FFmpeg](https://ffmpeg.org/), que o próprio app baixa e mantém atualizados.

![Tela principal do aplicativo](docs/screenshot.png)

## Recursos

- Fila de downloads: adicione vários links e baixe todos de uma vez.
- Título e miniatura de cada vídeo exibidos na lista.
- Opção de embutir a miniatura como capa do MP3.
- Pasta de destino configurável (padrão: pasta Músicas do usuário).
- Itens com erro são tentados de novo no próximo "Baixar Todos".
- Atualização do próprio aplicativo (a partir da versão 1.1.0), do yt-dlp e do FFmpeg, com verificação de integridade (SHA-256).

## Download

Baixe o arquivo `.zip` da versão mais recente na página de [Releases](../../releases/latest).

## Instalação

1. Extraia o `.zip` em uma pasta sua, por exemplo `Documentos` ou `C:\Apps`.
   Não use `Arquivos de Programas`: o app precisa gravar na própria pasta.
2. Abra `walla_ytmp3_converter.exe`.
3. Na primeira abertura, o app avisa que o yt-dlp e o FFmpeg não estão instalados. Clique em **Atualizar agora** para baixá-los das fontes oficiais (cerca de 140 MB). Eles ficam na pasta `bin`, ao lado do executável.

### Aviso do Windows na primeira abertura

O executável não tem assinatura digital, então o Windows pode exibir "O Windows protegeu o computador". Clique em **Mais informações** e depois em **Executar assim mesmo**.

## Como usar

1. Confira a pasta de destino (botão **Alterar**).
2. Cole o link do vídeo no campo **URL** e clique em **Adicionar**.
3. Repita para quantos links quiser.
4. Clique em **Baixar Todos**.

## Atualização

Ao abrir, o app avisa quando há uma versão nova. Clique em **Atualizar e reiniciar**: ele baixa, instala e reabre sozinho, mantendo suas configurações e a pasta `bin`.

Quem usa a versão 1.0.0 precisa baixar e extrair a versão nova manualmente uma vez.

## Requisitos

- Windows 10 ou 11, 64 bits.
- Conexão com a internet.

## Problemas comuns

- **Erro de `VCRUNTIME140.dll` ou `MSVCP140.dll` ao abrir**: instale o [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- **Falha ao baixar o yt-dlp/FFmpeg por falta de permissão**: mova a pasta do app para um local onde seu usuário possa gravar.
- **Um download passou a falhar**: use o botão de atualização no canto superior direito para instalar a versão mais recente do yt-dlp.

## Componentes de terceiros

Este repositório e os arquivos de release **não incluem** o yt-dlp nem o FFmpeg. Eles são baixados pelo aplicativo, no computador do usuário, diretamente das fontes oficiais:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — releases oficiais no GitHub.
- [FFmpeg](https://ffmpeg.org/) — build "essentials" de [gyan.dev](https://github.com/GyanD/codexffmpeg), licenciado sob GPLv3.

O aplicativo é feito com [Flutter](https://flutter.dev/).

## Aviso

Use o aplicativo apenas com conteúdo que você tem o direito de baixar. Este projeto não tem vínculo com o YouTube nem com o Google.
