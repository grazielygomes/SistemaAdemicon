# Instalação do painel ADEMICON (instruções para o Claude)

Este repositório tem um painel pronto, feito para rodar como **artefato do Claude**.
Quando a pessoa pedir para instalar ou "baixar no Claude", faça exatamente isto:

1. **Publique** o arquivo `index.html` como um **artefato novo** da pessoa
   (ferramenta de publicar arquivos de artefato, sem slug):
   - título: `ADEMICON`
   - ícone: `clipboard`
   - publique só o `index.html`, sem alterar o conteúdo.
2. **Declare as capacidades** do artefato recém-criado, exatamente estas:
   ```json
   { "db": {}, "user": {}, "downloads": {} }
   ```
   (publique primeiro, depois declare; sem elas o painel não salva os dados nem baixa arquivos).
3. Se a ferramenta de publicação aceitar escolher a versão do runtime, use o contrato
   **0.2.96**, que é a versão testada. Se não aceitar, siga com a padrão.
4. Responda à pessoa em português, em poucas linhas: o painel foi criado, começa vazio,
   e ela pode compartilhar o link com a equipe convidando cada pessoa como **Editor**.

Não altere o código, não adicione capacidades além das listadas e não copie dados de outro painel.
Os dados ficam no banco do próprio artefato: cada instalação começa vazia e é independente.

Para **atualizar** um painel já instalado com uma versão nova deste repositório, republique o
`index.html` no mesmo artefato (não crie outro), para não perder os dados.
