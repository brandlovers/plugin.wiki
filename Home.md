# Brand Lovers Plugin 

O Brand lovers Plugin permite que você mostre, em tempo real, avaliações e comentários do [Brand Lovers](https://brandlovers.com) no seu blog, e-commerce ou página corporativa. Bastam algumas linhas de código HTML e pronto. Não é necessário alterações no seu servidor para começar!

O plug-in enriquece o conteúdo das suas páginas, e-commerce ou blog e ajuda seus clientes com conteúdo relevante sobre produtos. Tudo isto diretamente no seu site usando os dados do BrandLovers em tempo real e com mínimo esforço para instalação. O plugin também contém as ferramentas de moderação e classificação de relevância de comentários.

## Como instalar o Brand Lovers Plugin
Para instalar o plugin bastam algumas linhas de código em duas etapas. _Veja Abaixo como instalar_:

Copie e cole o código abaixo e insira no final da sua página, logo acima do metatag: `</html>`. Se você tem várias páginas em seu site ou vários produtos você pode inserir o código abaixo no seu template principal. Não há problema em carregar o plugin no seu template principal já que o plugin somente é ativado nas páginas com conteúdo. Nota: Copie e instale o plugin usando o código abaixo. Lembre-se de incluir o atributo **async** o qual permite que o plugin seja carregado mais rapidamente.

`<!-- Brand Lovers Plugin -->`
`<script type="text/javascript" src="//api.brandlovers.com/v1/plugin.js" async></script>`

No local onde você gostaria de inserir os comentários do Brand Lovers insira o código abaixo:

`<div class="bl-comment">`

O Plugin irá automaticamente substituir o elemento `<div class="bl-comment">` pelo conteúdo interativo do Brand Lovers. Se você tiver que passar esta informação a um designer peça que ele/ela considere que este campo como uma marcação.


## Opções avançadas – Customizando o plugin
Você pode passar este código `<div class="bl-comment">` várias vezes em uma mesma página, caso você queira por exemplo permitir comentários em vários produtos distintos, como no caso de páginas de comercio eletrônico.

## Atributos
<table>
    <thead>
        <tr>
            <th>Nome</th>
            <th>Obrigatório</th>
            <th>Descrição</th>
            <th>Grupo</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>data-mode</td>
            <td>Sim</td>
            <td>
                <p>Modo de visualização dos comentários.</p>
                <strong>Produto</strong>
                <ul>
                    <li>action-shot</li>
                    <li>reviews</li>
                    <li>wheretobuy</li>
                </ul>
                <strong>Usuário</strong>
                <ul>
                    <li>user-posts</li>
                </ul>
            </td>
            <td>Produto, Usuário</td>
        </tr>
        <tr>
            <td>data-productid</td>
            <td>Sim</td>
            <td>Identificado único do produto</td>
            <td>Produto</td>
        </tr>
        <tr>
            <td>data-comment</td>
            <td>Não</td>
            <td>Opção para definir se o plugin irá exibir àrea para postagem de comentários</td>
            <td>Produto</td>
        </tr>
        <tr>
            <td>data-color</td>
            <td>Não</td>
            <td>Cor de fundo do plugin</td>
            <td>Produto, Usuário</td>
        </tr>
        <tr>
            <td>data-width</td>
            <td>Não</td>
            <td>Largura do componente em px</td>
            <td>Produto, Usuário</td>
        </tr>
        <tr>
            <td>data-num-comments</td>
            <td>Não</td>
            <td>Quantidade de comentários que serão exibidos</td>
            <td>Produto, Usuário</td>
        </tr>
        <tr>
            <td>data-show-profile-face</td>
            <td>Não</td>
            <td>Opção para definir se será exibido as fotos dos usuários</td>
            <td>Produto, Usuário</td>
        </tr>
        <tr>
            <td>data-font-color</td>
            <td>Não</td>
            <td>Cor da font dos comentários</td>
            <td>Produto, Usuário</td>
        </tr>
        <tr>
            <td>data-email</td>
            <td>Sim</td>
            <td>Email do usuário que será exibido os comentários</td>
            <td>Usuário</td>
        </tr>
    </tbody>
</table>

## Localização
Não se preocupe o plugin suporta localização. O plugin irá detectar a linguagem do usuário e mostrar o conteúdo no seu idioma nativo.

##Comentários diretamente do seu site 
Para realizar comentários diretamente do seu site é necessário fazer login com uma conta do Brand Lovers ou criar uma nova conta na hora


## Word Press Widget – Instalação manual
Este procedimento é opcional e se destina a usuários avançados.

O Plugin do Brand Lovers pode ser instalado manualmente. O código fonte está disponível em: https://github.com/brandlovers/wordpress-plugin

## Performance e velocidade
O plugin (arquivo .js) está armazenado em servidores de alta capacidade espalhadas pelo globo. Esta rede de servidores é capaz de suportar milhares de conexões por segundo. Esta tecnologia permite que o plugin do BrandLovers seja carregado com grande velocidade sem impactar o conteúdo do seu site, tudo isto sem complicar os requisitos técnicos no seu site. (se você tem curiosidade como isto funciona veja aqui CDN)

## FAQ
* O que é um identificador **BL:product** ?

Normalmente você não precisa definir este atributo. O plugin do Brand Lovers irá detectar o conteúdo do seu site com base na sua URL e mostrar o conteúdo correto.

Caso você queira mostrar comentários de diferentes produtos em uma mesma página você pode usar o BL:Product ID para diferenciar o conteúdo.

Um identificador BL é uma string exclusiva gerada pelo Brand Lovers que identifica unicamente cada produto, esta string é usada para procurar reviews e comentários na plataforma do Brand Lovers.

## Ajuda com o Plugin do Brand Lovers
Precisa de ajuda? Algo não ficou claro? Estamos sempre prontos para ajudar, basta enviar um email para: plugin-help@brandlovers.com