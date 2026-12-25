# Como atualizar os repositórios

Texto se muda no navegador, aqui no GitHub. Vídeo e pasta vão pelo GitHub Desktop. Os sites se atualizam sozinhos depois.

Os botões estão aqui com o nome em inglês, como no GitHub. Se o navegador traduzir a página, eles aparecem em português.

> [!IMPORTANT]
> **Tem palavra trocada no texto?** O Chrome acha que o GitHub inteiro é em inglês e "traduz" o que já está em português. O arquivo continua certo. Para resolver, clique no ícone de tradução na barra de endereço, abra os três pontos e escolha **Nunca traduzir este site**.

## Onde fica cada coisa

| Quero mudar | Abra |
|---|---|
| A página inicial da organização | [profile/README.md](https://github.com/2E-Tech/.github/blob/main/profile/README.md) |
| Instagram, cidade ou horário | [os lugares onde eles aparecem](#quando-o-contato-mudar) |
| Um serviço | [serviços](https://github.com/2E-Tech/documentacao/blob/main/01-empresa/servicos.md) |
| Como atender, orçar ou entregar | [atendimento](https://github.com/2E-Tech/documentacao/tree/main/03-atendimento) |
| Um procedimento de bancada | [bancada](https://github.com/2E-Tech/documentacao/tree/main/04-bancada) |
| Ordem de serviço, orçamento ou laudo | [modelos](https://github.com/2E-Tech/documentacao/tree/main/05-modelos) |
| Logo, cores ou ícones | [marca](https://github.com/2E-Tech/documentacao/tree/main/06-marca) |
| Um vídeo | [videos](https://github.com/2E-Tech/videos#pôr-um-vídeo-novo) |

## Mudar um texto

1. Abra o arquivo no GitHub e clique no lápis, no alto à direita.
2. Edite. A aba **Preview** mostra como vai ficar.
3. Clique em **Commit changes**, escreva [o que mudou](#mensagem-do-commit) e confirme.

## Enviar vídeo ou vários arquivos

Pelo navegador, o GitHub só aceita arquivo de até 25 MB. Para o resto, use o [GitHub Desktop](https://desktop.github.com).

1. **Só na primeira vez:** em **File > Clone repository**, escolha o repositório da 2E-Tech e a pasta no computador. Se a pasta já existe, use **File > Add local repository**.
2. Antes de mexer, clique em **Fetch origin** e, se aparecer, em **Pull origin**. Isso traz o que mudou pelo navegador.
3. Faça as mudanças na pasta.
4. No GitHub Desktop, confira a lista de arquivos, escreva [o que mudou](#mensagem-do-commit) e clique em **Commit to main**.
5. Clique em **Push origin**. Sem esse passo, nada é publicado.

O GitHub recusa arquivo acima de 100 MB.

## Os sites

A [documentação](https://2e-tech.github.io/documentacao/) e os [vídeos](https://2e-tech.github.io/videos/) também são sites, em português de verdade e bons de ler no celular. É o link deles que se manda para um cliente.

Eles são montados a partir dos mesmos arquivos e se atualizam cerca de um minuto depois do commit. Fez uma página nova? Ponha o link dela na lista **Tudo o que tem aqui** do [README da documentação](https://github.com/2E-Tech/documentacao/blob/main/README.md). O menu do site sai dessa lista.

## Quando o contato mudar

O Instagram aparece em vários lugares. Mude em todos no mesmo dia:

- **Documentação e site:** comece por [contato](https://github.com/2E-Tech/documentacao/blob/main/01-empresa/contato.md) e pelos [ajustes do site](https://github.com/2E-Tech/documentacao/blob/main/_config.yml). A [conferência automática](#conferência-automática) lista as páginas que ficaram com o endereço antigo.
- **Organização:** a [página inicial](https://github.com/2E-Tech/.github/blob/main/profile/README.md), a [ajuda](https://github.com/2E-Tech/.github/blob/main/SUPPORT.md), os [formulários](https://github.com/2E-Tech/.github/blob/main/.github/ISSUE_TEMPLATE/config.yml) e o [perfil](https://github.com/organizations/2E-Tech/settings/profile).
- **Vídeos:** a [página de vídeos](https://github.com/2E-Tech/videos/blob/main/index.html) e o [README](https://github.com/2E-Tech/videos/blob/main/README.md).
- **Licença:** o arquivo `LICENSE` de cada repositório.
- **Imagens e papéis:** o banner da página inicial, o fim dos vídeos e os [modelos para imprimir](https://github.com/2E-Tech/documentacao/tree/main/05-modelos) têm o @ escrito e precisam ser refeitos.

## Mensagem do commit

Escreva o assunto, dois pontos e o que mudou. Quem ler daqui a um ano precisa entender sem abrir o arquivo.

| Assim | E não assim |
|---|---|
| `contato: troca o link do Instagram` | `update` |
| `videos: publica montagem de PC` | `video novo final 2` |
| `modelos: aumenta o campo de defeito na ordem de serviço` | `ajustes` |

Um assunto por commit. Se mexeu em duas coisas diferentes, faça dois.

Mudou algo que interessa a quem lê? Escreva também uma linha no histórico: [documentação](https://github.com/2E-Tech/documentacao/blob/main/CHANGELOG.md) ou [vídeos](https://github.com/2E-Tech/videos/blob/main/CHANGELOG.md).

## Conferência automática

Os repositórios `documentacao` e `videos` se conferem sozinhos a cada envio. Um **✓** verde ao lado do commit quer dizer que está tudo certo. Um **✗** vermelho quer dizer que algo quebrou: clique nele, depois em **Details**, e leia a lista de problemas.

Para conferir antes de enviar, abra o terminal na pasta do repositório e rode `node ferramentas/conferir.mjs`.

## O que nunca publicar

Tudo aqui é público, para qualquer pessoa e para o Google.

- Ordem de serviço preenchida, nome, CPF, telefone, endereço ou conversa de cliente.
- Senha, chave de acesso ou código de recuperação.
- Foto ou vídeo que identifique um cliente, sem autorização escrita.
- Esquema elétrico ou boardview que não seja aberto pelo fabricante.
- Promessa que a empresa não cumpre. O que é anunciado [vira obrigação](https://github.com/2E-Tech/documentacao/blob/main/03-atendimento/regras-da-lei.md#depois-do-conserto).

> [!CAUTION]
> Publicou algo por engano? Apagar o arquivo não basta, porque o histórico guarda a versão antiga. Deixe o repositório privado em **Settings > General > Change visibility** e limpe o histórico antes de abrir de novo. Se foi uma senha, troque na hora.
