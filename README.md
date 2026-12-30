# Agora vai: cartão digital de 03/01/2027

Página única da série "Agora vai". A pessoa escreve durante a mensagem, gera a imagem do cartão, salva no celular e recebe o convite para o Maná, o devocional da Central no WhatsApp.

## Como publicar

É um site estático. Basta servir o arquivo `index.html` em um endereço com **HTTPS** (o botão de salvar no iPhone depende disso). Não há instalação, build, servidor nem variável de ambiente.

## Dados e segurança

- Não tem cadastro, banco de dados, cookies, rastreamento nem uso de IA.
- O que a pessoa escreve fica só no navegador dela (`localStorage`, chave `agoravai-2027-01-03`), para não se perder se a página recarregar. O botão "Apagar o que escrevi" remove tudo.
- A imagem é gerada no próprio aparelho.
- A página não carrega nada de fora: fonte, marcas e código estão dentro do arquivo.
- A política de segurança no topo do arquivo (`Content-Security-Policy`) faz o navegador bloquear envio de dados e arquivos externos. Se for incluir medição de acesso, ela precisa ser ajustada.
- O único link externo é o do canal do Maná no WhatsApp.

## O que conferir antes do culto

1. iPhone (Safari): gerar o cartão, tocar em "Salvar imagem" e escolher "Salvar Imagem" no menu.
2. Android (Chrome): gerar o cartão, tocar em "Salvar imagem" e achar a imagem na galeria ou em Downloads.
3. Abrir o link pelo WhatsApp: se o botão não salvar, tocar e segurar a imagem.
4. Depois de salvar ou compartilhar, o convite do Maná sobe por cima do cartão, uma única vez. "Quero receber" leva ao canal certo e "Agora não" volta ao cartão. Ao salvar de novo, o convite não aparece.

## O que não está aqui

O histórico entre domingos e as outras semanas da série ficam para a próxima versão, que parte do protótipo "Meu Agora vai".
