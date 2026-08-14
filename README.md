# Prof. Sérgio Portari

Aplicativo Android desenvolvido para exibir o site [sergioportari.com.br](https://sergioportari.com.br) utilizando uma WebView otimizada.

## Funcionalidades

- Visualização do site diretamente no app
- Suporte a downloads de arquivos publicados no site
- Links externos são abertos no navegador padrão do dispositivo

## Como compilar

1. Abra o projeto no Android Studio.
2. Sincronize o Gradle e as dependências.
3. Gere o arquivo `.aab` (para Play Store) ou `.apk` (para testes).

## Publicacao no Google Play em 2026

O aplicativo usa `targetSdk 36`, exigido para as atualizacoes publicadas a
partir de 31 de agosto de 2026. A versao atual do projeto e `versionCode 3`
e `versionName 1.02`.

Antes do envio, conclua no Play Console:

- a verificacao da identidade da conta de desenvolvedor;
- o registro do nome de pacote `br.com.sergioportari`;
- a comprovacao usando a chave de assinatura do app, quando solicitada.

A chave privada nao deve ser armazenada neste repositorio. O bundle gerado
localmente sem uma configuracao de assinatura e apenas para validacao; para
publicar, gere ou use a chave de upload cadastrada no Play Console e produza
um bundle de release assinado.

## Autor

Prof. Dr. Sérgio Carlos Portari Júnior

## Licença

Projeto destinado ao uso pessoal, educacional e divulgação de conteúdos do professor.
