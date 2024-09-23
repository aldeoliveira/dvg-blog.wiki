# Models da aplicação Blog

A aplicação Blog possui três models:
1. **Profile**, que guarda informações adicionais sobre os usuários do Blog.
2. **Tag**, que representa uma categoria na qual postagens do Blog pode ser agrupadas.
3. **Post**, que guarda o conteúdo das postagens dos usuário no Blog.

## O model _Profile_

| Campo   | Descrição                                                      |
|---------|----------------------------------------------------------------|
| user    | Uma associação um-para-um de um usuário Django com um profile. |
| website | Uma URL opcional com informações adicionais sobre o usuário.   |
| bio     | Um text curto opcional sobre o usuário.                        |

## O model _Tag_

| Campo       | Descrição                                                      |
|-------------|----------------------------------------------------------------|
| name        | Nome da categoria representada pela tag.                       |
| description | Descrição breve do tipo de elemento que essa categoria agrupa. |

## O model _Post_

| Campo            | Descrição                                                           |
|------------------|---------------------------------------------------------------------|
| title            | Título único do post.                                               |
| subtitle         | Clarificador opcional sobre o conteúdo do post.                     |
| slug             | Um identificador único e legível do post para ser utilizado na URL. |
| body             | Conteúdo do post.                                                   |
| meta_description | Uma descrição opcional para engines de busca, como o Google.        |
| date_created     | Um timestamp da criação do post.                                    |
| date_modified    | Um timestamp da última alteração no post.                           |
| publish_date     | Um timestamp opcional de quando o post ficar ativo.                 |
| published        | Mostra se o post está disponível para os usuários.                  |
| author           | Uma referência para o profile de quem escreveu o post.              |
| tags             | Uma lista de tags associadas ao post, se houver alguma.             |
