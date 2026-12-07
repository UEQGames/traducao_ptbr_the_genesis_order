# The Genesis Order — Tradução PT-BR (RC)

Tradução não oficial de **The Genesis Order** para português brasileiro, distribuída como patches delta para Windows.

> **Status:** Release Candidate `d6929a46` — **validação manual desta revisão ainda pendente**. O candidato anterior foi jogado até o fim, mas isso não substitui o teste desta revisão.

## Download

Baixe o ZIP completo na seção **Releases** deste repositório. **Não utilize "Code → Download ZIP"** para instalar a tradução.

[Ver Releases](../../releases)

## Conteúdo

O pacote reúne a tradução acumulada para PT-BR, incluindo:
- diálogos e conteúdo textual da campanha;
- elementos de interface, mapas e tutoriais;
- biografias e atributos em 39 imagens de perfil (13 personagens);
- nove falas revisadas em contexto nesta revisão.

O manifesto inclui **297 arquivos** com hashes do original, do resultado traduzido e de seus patches.

## Instalação — Windows

1. Feche The Genesis Order.
2. Baixe o arquivo `The-Genesis-Order-PT-BR-RC-d6929a46.zip` na seção Releases.
3. Extraia **todo** o conteúdo em uma pasta separada.
4. Execute `Instalar.cmd`.
5. Selecione a pasta principal do jogo, que contém `Game.exe` e `www`.
6. Aguarde a confirmação antes de iniciar o jogo.

O instalador verifica os arquivos por SHA-256 antes de aplicar as diferenças binárias. Caso encontre versão ou arquivo incompatível, interrompe a instalação. Guarde o backup `Backup-Traducao-PTBR-d6929a46` criado na pasta do jogo.

## Restaurar o jogo

Feche o jogo, abra `Restaurar.cmd` na pasta do pacote extraído e selecione a mesma instalação. A restauração depende do backup criado na instalação. Os saves não fazem parte dos arquivos modificados pelo patch.

## Compatibilidade e limitações

- **Plataforma:** Windows, com Windows PowerShell e biblioteca de patches do próprio sistema.
- **Jogo:** exige uma cópia legítima que corresponda aos hashes do manifesto.
- **Versão do jogo:** o pacote não declara um número comercial de build universal; a compatibilidade é verificada arquivo por arquivo.
- **Estado dos testes:** o candidato anterior foi concluído em jogo; esta revisão RC ainda necessita de validação manual.

## Integridade do download

Compare o SHA-256 do ZIP baixado com o valor em `SHA256SUMS.txt` anexado à Release.

## Aviso legal

Este é um projeto de fã, independente e não oficial. The Genesis Order e seus elementos pertencem aos respectivos titulares. É necessária uma cópia legítima e compatível do jogo. O pacote distribui patches delta e ferramentas de aplicação, não uma cópia completa do jogo.
