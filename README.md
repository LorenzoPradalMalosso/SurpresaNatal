# 🎄 Nosso Natal

> Um presente digital interativo para celebrar relacionamentos por meio de mensagens, fotos, músicas e surpresas natalinas.

O **Nosso Natal** é uma página criada em HTML, CSS e JavaScript que permite personalizar uma experiência visual e compartilhar o resultado como um único arquivo. Todos os recursos necessários são incorporados ao arquivo exportado, sem depender de servidores ou serviços externos.

## Sobre o projeto

Este sistema foi desenvolvido a partir da ideia e da experiência oferecida pelo site **Lovepanda**, adaptada e implementada como uma aplicação própria para criar presentes digitais com tema natalino.

A apresentação combina uma cena festiva em uma única página, um contador do relacionamento, uma carta personalizada e itens interativos que podem ser desbloqueados pelo visitante.

## Funcionalidades

- Edição dos nomes e da data do relacionamento.
- Contador automático com anos, meses e dias.
- Personalização de mensagens e da carta final.
- Até 12 recordações em formato de bolinhas natalinas.
- Até 5 presentes interativos.
- Inclusão de fotos por meio do próprio navegador.
- Música opcional incorporada ao arquivo exportado.
- Efeitos sonoros e controle de áudio.
- Visualização em tela cheia.
- Animações adaptadas para usuários que preferem movimento reduzido.
- Exportação de uma página final independente.
- Importação e exportação de rascunhos em formato JSON.

## Tecnologias utilizadas

- HTML5.
- CSS3.
- JavaScript puro.
- APIs nativas do navegador, como `FileReader` e `Blob`.
- Recursos incorporados diretamente no arquivo, sem bibliotecas externas.

Não é necessário instalar frameworks, pacotes ou dependências.

## Requisitos

- Navegador moderno: Google Chrome, Microsoft Edge, Firefox ou Safari.
- Arquivo `index.html` do projeto.
- Para publicação: uma conta no GitHub, opcionalmente.

## Primeiros passos

1. Faça o download ou a cópia deste repositório.
2. Abra o arquivo `index.html` no navegador.
3. Clique no botão **Personalizar**.
4. Preencha as informações solicitadas no editor.
5. Utilize **Visualizar presente** para conferir o resultado.
6. Exporte o arquivo final para compartilhar ou publicar.

## Personalização

### Informações principais

No editor, é possível alterar:

- O título da experiência.
- Os nomes das pessoas.
- A data de início do relacionamento.
- A mensagem apresentada na página principal.
- O texto da carta.

### Recordações

Cada recordação pode conter:

- Uma imagem.
- Um título.
- Uma mensagem.

O sistema aceita de 1 a 12 recordações.

### Presentes

Cada presente pode conter:

- Um título.
- Uma mensagem ou surpresa.
- Uma configuração visual personalizada.

O sistema aceita de 1 a 5 presentes.

## Como salvar o progresso

Durante a edição, use a opção para exportar o rascunho JSON. Esse arquivo permite:

- Continuar a personalização posteriormente.
- Recuperar os dados após fechar ou recarregar o navegador.
- Corrigir ou alterar informações antes da publicação.

O rascunho não substitui o arquivo HTML final e não deve ser enviado como página publicada.

## Como gerar o presente final

1. Finalize as informações no editor.
2. Confira todas as mensagens e imagens na visualização.
3. Clique em **Baixar index.html final**.
4. Guarde o arquivo gerado.

O arquivo exportado inclui o conteúdo, as fotos e a música opcional. Ele pode ser aberto diretamente no navegador ou publicado em um serviço de hospedagem estática.

## Publicação no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie o `index.html` final para a raiz do repositório.
3. Acesse **Settings**.
4. Abra a seção **Pages**.
5. Em **Build and deployment**, selecione:
   - **Deploy from a branch**.
   - Branch: `main`.
   - Folder: `/ (root)`.
6. Salve as configurações e aguarde a geração do endereço público.
7. Teste a página no computador e no celular antes de compartilhá-la.

Não é necessário enviar o rascunho JSON ou os arquivos originais das imagens.

## Privacidade e conteúdo

O GitHub Pages deixa o conteúdo disponível publicamente para qualquer pessoa com o endereço da página. Fotos, mensagens e áudio incorporados ao arquivo HTML podem ser visualizados ou obtidos por quem acessar a página.

Antes de publicar:

- Evite informações pessoais sensíveis.
- Confirme se existe autorização para compartilhar fotos.
- Considere utilizar uma hospedagem privada quando o conteúdo precisar ser restrito.

O editor não envia os dados para um servidor. Contudo, depois de publicado, o conteúdo fica hospedado publicamente conforme as configurações do serviço utilizado.

## Estrutura do projeto

```text
SurpresaNatal/
├── index.html
└── README.md
```

- `index.html`: aplicação principal, editor, apresentação e recursos visuais.
- `README.md`: documentação de uso e publicação do projeto.

## Solução de problemas

### A página não abre corretamente

- Abra o arquivo `index.html` em um navegador atualizado.
- Utilize um navegador compatível com JavaScript moderno.
- Verifique se o arquivo não foi renomeado incorretamente.

### A imagem não aparece

- Confirme se o formato da imagem é suportado pelo navegador.
- Tente exportar novamente após selecionar uma imagem menor.
- Evite nomes ou caminhos locais que dependam da máquina usada para editar.

### A música não toca

- Navegadores podem exigir interação do usuário antes de iniciar o áudio.
- Clique no botão de som ou em outro controle da página.
- Confirme se o arquivo de áudio foi selecionado antes da exportação.

### O texto não foi salvo

- Use o rascunho JSON antes de fechar ou atualizar a página.
- Confirme se o navegador permitiu o download do arquivo exportado.

## Créditos

Projeto inspirado na ideia do site **Lovepanda**, adaptado e desenvolvido como uma experiência natalina personalizada.

## Licença

Este projeto foi criado para uso pessoal e personalização de presentes digitais. Recursos visuais, músicas e imagens de terceiros devem ser utilizados somente quando houver autorização ou licença adequada.

---

Desenvolvido por Lorenzo Pradal Malosso | 22/12/2026