# The Genesis Order — Tradução PT-BR

Tradução não oficial de **The Genesis Order** para **Português Brasileiro (PT-BR)**, desenvolvida com foco na fidelidade à narrativa, na consistência dos diálogos e na preservação da experiência original do jogo.

O projeto abrange diálogos, escolhas, elementos de interface, menus, mapas, tutoriais e conteúdos visuais traduzidos. A distribuição é feita por **patches delta**, com verificação de integridade, backup dos arquivos originais e procedimento de restauração.

**Status do projeto:** tradução concluída, testada e validada em jogo pelo autor.  
**Identificação do pacote:** `d6929a46`  
**Plataforma:** Windows  
**Distribuição:** gratuita, não oficial, destinada a instalações legítimas e compatíveis do jogo.

## Download

A tradução está disponível na página oficial de lançamentos do projeto:

**[Baixar The Genesis Order — Tradução PT-BR](https://github.com/UEQGames/traducao_ptbr_the_genesis_order/releases)**

O pacote reúne os arquivos necessários para aplicar a tradução e restaurar os arquivos originais, quando necessário.

## Conteúdo da tradução

O trabalho contempla:

- Diálogos e demais textos da campanha.
- Elementos de interface, menus, mapas e tutoriais.
- Biografias e atributos traduzidos em **39 imagens de perfil**, correspondentes a **13 personagens**.
- Revisões de contexto, terminologia e consistência textual.
- Ajustes pontuais em nove falas na revisão identificada como `d6929a46`.

O manifesto de instalação contempla **297 arquivos**, com hashes dos arquivos originais, dos resultados traduzidos e dos respectivos patches.

## Instalação — Windows

1. Feche **The Genesis Order** antes de iniciar.
2. Acesse a seção [Releases](https://github.com/UEQGames/traducao_ptbr_the_genesis_order/releases) e baixe `The-Genesis-Order-PT-BR-RC-d6929a46.zip`.
3. Extraia todo o conteúdo do arquivo ZIP para uma pasta de sua preferência.
4. Execute **`Instalar.cmd`**.
5. Selecione a pasta principal do jogo, que contém `Game.exe` e a pasta `www`.
6. Aguarde a verificação dos arquivos e a conclusão da instalação.
7. Inicie o jogo normalmente.

O instalador compara os arquivos originais com os hashes **SHA-256** previstos no manifesto antes de aplicar os patches. Se identificar arquivos incompatíveis ou já modificados, a operação será interrompida para evitar alterações indevidas.

Durante a instalação, é criado um backup na pasta do jogo:

`Backup-Traducao-PTBR-d6929a46`

**Importante:** preserve esse backup para permitir a restauração dos arquivos originais.

## Restauração dos arquivos originais

Para desfazer a instalação:

1. Feche o jogo.
2. Execute **`Restaurar.cmd`** a partir do pacote extraído.
3. Selecione a mesma pasta do jogo utilizada na instalação.
4. Siga as instruções apresentadas para restaurar os arquivos originais.

A restauração depende do backup criado pelo instalador. Os arquivos de progresso do jogador (*saves*) não fazem parte dos arquivos modificados pelo patch.

## Compatibilidade

A tradução utiliza patches delta destinados a arquivos específicos do jogo.

- **Sistema operacional:** Windows.
- **Instalação necessária:** uma cópia legítima e compatível de The Genesis Order.
- **Identificação de compatibilidade:** conferência dos arquivos originais por hashes SHA-256.
- **Validação:** tradução testada e validada em jogo pelo autor, incluindo a conclusão da campanha.

Versões diferentes do jogo podem apresentar alterações nos arquivos internos. Por isso, o instalador não aplica patches quando os hashes não correspondem aos esperados.

Essa verificação é uma medida de segurança para evitar modificações em instalações não compatíveis.

## Integridade do pacote

O arquivo `SHA256SUMS.txt`, disponibilizado junto ao lançamento, permite conferir se o ZIP foi baixado corretamente.

A instalação também realiza verificações de integridade dos arquivos do jogo antes de aplicar a tradução.

## Suporte e problemas

Se encontrar algum problema, utilize a seção de [Issues do repositório](https://github.com/UEQGames/traducao_ptbr_the_genesis_order/issues).

Ao relatar um erro, informe, se possível:

- A mensagem exibida pelo instalador ou restaurador.
- A versão e a origem da sua instalação do jogo.
- O nome do arquivo indicado como incompatível, caso exista.
- Uma captura de tela, quando o problema for visual ou textual.

Essas informações ajudam a distinguir problemas de instalação, incompatibilidade de versão e eventuais erros de tradução.

## Direitos autorais e distribuição

**The Genesis Order** e seus personagens, marcas, imagens, áudio, textos e demais elementos originais pertencem aos respectivos detentores dos direitos.

Esta é uma tradução **independente, gratuita e não oficial**, criada por fãs e sem vínculo, afiliação ou endosso dos responsáveis pelo jogo.

O pacote distribui patches delta e ferramentas de instalação/restauração. **Não inclui uma cópia completa do jogo.** Para utilizar a tradução, é necessário possuir uma instalação legítima e compatível.

Consulte também o arquivo [LICENSE_NOTICE.md](LICENSE_NOTICE.md) para informações adicionais.

---

**Projeto de tradução PT-BR — UEQGames**  
*Feito para quem prefere explorar os mistérios de The Genesis Order em português brasileiro.*
