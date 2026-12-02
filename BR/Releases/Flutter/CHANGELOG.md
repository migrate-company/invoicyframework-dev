# Changelog

## 0.1.4

Acompanha o AAR 1.50.06, que corrige a falha de licenca em aplicativos com R8
ligado. Nenhuma mudanca na API Dart.

- **"Licenca invalida" em aplicativos de release no Android.** O `jjwt`, que
  gera o token de licenca, alcanca sua implementacao apenas por reflexao. Como
  nada a referencia estaticamente, o R8 do aplicativo a removia como codigo
  morto, e a emissao falhava com `Licenca invalida` seguida de um
  NullPointerException na conversao de layout -- o cadastro da empresa nunca
  chegava a ser carregado.

  O AAR passa a entregar as regras de keep necessarias, embutidas nele e
  aplicadas sozinhas pelo R8 de quem consome. **Nada a fazer no seu aplicativo
  alem de atualizar o SDK.**

  Se voce ja tinha contornado isto com regras proprias de ProGuard, elas podem
  sair -- mas mante-las nao causa problema.

## 0.1.3

Nativo em 01.50.06 e AAR em 1.50.05. Nenhuma mudanca na API Dart.

- **Biblioteca nativa de 01.50.02 para 01.50.06** (Windows e Linux). O
  change-log completo do framework vai no pacote, em `native/`. Um item merece
  destaque para quem usa este SDK:

  > *01.50.04, item 09 -- Correcao no retorno das funcoes que devolvem texto
  > (EmiteDocumento, ObtemParametro, RelatorioPendentes, ExecuteCommand e
  > demais): com chamadas simultaneas de mais de uma thread, a funcao podia
  > devolver o retorno de outra chamada ou um conteudo em montagem/liberado.*

  O SDK chama o nativo dentro de `Isolate.run`, que executa fora da main thread.
  Uma aplicacao que dispare duas emissoes concorrentes estava exposta a isso ate
  a 0.1.2.

  Entram tambem: NF-e/NFC-e com CRT=4 (MEI), erro de validacao em contingencia
  passando a ser devolvido a aplicacao, rejeicao 999 para CNPJ emissor nao
  configurado, o parametro TEMPO_ENVIO_PENDENTES e correcoes na sincronizacao
  dos pendentes e na configuracao de proxy.

- **O aplicativo podia FECHAR durante a emissao no Android.** O ksoap2
  desserializa a resposta SOAP com recursao mutua, uma chamada por nivel de
  aninhamento do XML; quando ela estoura vem um `StackOverflowError`, que e
  `Error` e nao `Exception`, e escapava do `catch (Exception)` da camada SOAP.
  Como a biblioteca Android roda na thread de quem a chamou, o Error subia ate o
  topo dessa thread e derrubava o processo -- sem excecao Dart, sem retorno, sem
  log. Passa a ser tratado como falha de comunicacao.

  Vale para quem usa este SDK: o `Isolate.run` e o MethodChannel nao executam na
  main thread, e uma thread comum do Android tem cerca de 1 MB de pilha.

- **AAR em 1.50.05, sem suporte a SAT.** A API publica da biblioteca Android nao
  mudou -- `ConfiguraSAT`, `ConfiguraCanalSAT` e `ConfiguraInterfaceSAT`
  continuam existindo e passam a devolver erro. Para quem usa o SDK os efeitos
  sao: `EMITIR_SAT` deixa de ter efeito, e `TIPO_CONTINGENCIA=2` (contingencia
  pelo SAT) passa a valer 1, contingencia offline.

  O artefato `info.migrate:zpm-sat` deixa de ser publicado, e o `sync_native.bat`
  deixou de exigi-lo no POM do AAR.

- **Falha de licenca agora diz o motivo.** Os tres metodos da verificacao de
  licenca tinham `catch` vazio, entao credencial recusada, rede bloqueada e JSON
  inesperado viravam o mesmo `Licenca invalida` sem causa apuravel. As
  credenciais nao vao para o log.

- **`LOG_NIVEL` passou a funcionar.** O `switch` que o interpretava nao tinha
  `break` em nenhum caso, entao o nivel era sempre DEBUG, qualquer que fosse o
  valor configurado.

## 0.1.2

Correcao de um defeito que impedia QUALQUER configuracao no Android. Nenhuma
mudanca na API Dart.

- **`configuraInvoicy` falhava sempre no Android**, com
  `ChamadaNativaException: configuraInvoicy devolveu 0 (o canal devolveu nulo)`.
  O mesmo valia para `ambienteEmissao`, `configura`, `configuraDiretorio` e
  `arquivoSistema` -- todas as operacoes sem retorno.

  A causa estava em `impl_canal.dart`: um unico `_chama<T>` tratava retorno nulo
  como erro sempre que `T != Null`, e para `T == void` esse teste da verdadeiro.
  O shim Java responde `success(null)` para operacoes sem retorno, que e o
  resultado correto delas -- quem confere o codigo da fachada Java e o `exigeUm`
  do lado Java, que converte retorno != 1 em `PlatformException`.

  O helper foi separado em dois: `_pede<T>` para quem espera valor (`versao`,
  `emiteDocumento`), onde nulo continua sendo erro, e `_executa` para quem nao
  espera. Quem chama declara o que quer, em vez de o codigo deduzir por
  comparacao de tipo em tempo de execucao.

- **AAR em 1.50.04.** A biblioteca Android foi renumerada para acompanhar a
  versao do framework nativo, em vez de seguir uma serie propria. A codificacao
  de `Versao()` continua a do desktop (introduzida na 1.40.16): `0x015004` vira
  `15004`.

- Novo `test/impl_canal_test.dart`, com o canal mockado, travando esse contrato:
  operacao sem retorno aceita nulo, operacao com retorno o rejeita, e
  `PlatformException` continua virando `ChamadaNativaException`. Era a lacuna que
  deixou o defeito chegar ao cliente -- os testes cobriam a tabela de
  capacidades e o trilho FFI, nunca a camada do canal.

## 0.1.1

Correcao de empacotamento do Android. Nenhuma mudanca na API Dart.

- **O Android nao emitia: o aplicativo fechava na primeira emissao.** O AAR
  trazia `ksoap2.jar` e `sat.jar` embutidos em `libs/`, declarados no projeto
  Android como `implementation fileTree(...)` -- o que os embute no AAR mas
  **nao os declara no POM**. Consumido pelo Maven, o AAR chegava sem as 403
  classes dessas duas bibliotecas. O aplicativo compilava, subia e respondia
  `versao()`, e morria com `NoClassDefFoundError` na primeira chamada que usa
  SOAP, ou seja, na emissao. Diagnosticado em 15/10/2026 a partir do APK de um
  cliente.

  Os dois passam a ser artefatos Maven proprios -- `info.migrate:ksoap2` e
  `info.migrate:zpm-sat` -- declarados no POM do AAR, e acompanham o pacote em
  `invoicy_framework/android/repo/`.

- AAR atualizado para **1.40.16**. A versao mudou junto com a correcao para que
  nenhum cache do Gradle resolva o AAR anterior, que tem o defeito.

- **O `Versao()` do Android passou a usar a codificacao do desktop.** A fachada
  Java devolvia a constante crua (`0x014015` = 81941) -- uma terceira
  codificacao da mesma ideia, que so existia ali. Agora aplica o mesmo
  `atoi(sprintf("%lx", ...))` do C++ e devolve `14016` para a versao 01.40.16,
  igual ao Windows e ao Linux. `impl_canal.dart` passou a decodificar com
  `versaoDeDigitosDecimais`, o mesmo do desktop.

  Para quem usa `versao()` nada muda -- era justamente o ponto de a fachada
  expor so a string. Para quem le `versaoBruta()` no Android, o numero muda: de
  81941 para 14016. Um AAR 1.40.15 ainda em campo continua devolvendo o valor
  antigo, e por isso a decodificacao segue morando na implementacao de cada
  plataforma.

- Corrigido de passagem um erro de documentacao: cinco lugares diziam que o
  `Versao()` do Android devolvia `86037`, que e `0x015015` (01.50.15). O valor
  de `0x014015` e `81941`.

## 0.1.0

Primeira versao distribuivel. Uma API Dart, tres plataformas, sem codigo condicional no
aplicativo que consome.

### Plataformas

- **Windows x64** -- `dart:ffi` sobre `InvoiCyFramework.dll`. O CMake do plugin coloca a
  DLL junto do executavel. A DLL e autocontida: nenhum redistribuivel a instalar.
- **Linux x64** -- `dart:ffi` sobre `libInvoiCyFramework.so`, compilada em CentOS 7 para
  alcancar tambem as distribuicoes mais novas. Depende de `libcurl.so.4`,
  `libxml2.so.2`, `libz.so.1` e `libusb-1.0.so.0`; o OpenSSL e estatico.
- **Android (API 24+)** -- `MethodChannel` sobre um shim Java, sobre o AAR
  `info.migrate:invoicyframework-android`. O AAR acompanha o pacote em um repositorio
  Maven em arquivo, entao nao ha repositorio a configurar do lado de quem integra.

### API

- `InvoicyFramework.abre()` -- uma instancia por processo, espelhando a biblioteca, que
  tem estado global.
- **Toda a API e assincrona**, inclusive `versao()`. E o preco de o Android ir por canal
  de plataforma, e o que permite a mesma assinatura nas tres plataformas.
- `configuraInvoicy(ambiente:, cnpj:, chaveAcesso:, chaveParceiro:)` -- o `ambiente` e
  **obrigatorio** e vai primeiro. As credenciais sao gravadas por ambiente; a ordem
  inversa as grava sob o ambiente errado sem produzir erro nenhum. Nesta API a ordem
  errada nao e expressavel.
- `ambienteEmissao`, `configura`, `emiteDocumento`, `configuraDiretorio`,
  `arquivoSistema`, `log`, `identidadeModulo`.
- `emiteDocumento` emite, consulta ou envia evento conforme o **elemento raiz do XML**.
  No desktop roda em isolate separada; no Android, num executor de uma thread. A
  interface nao congela.
- `Ambiente` como enum em vez de `1`/`2` crus.
- Excecoes tipadas -- `BibliotecaNativaException` (com a lista de caminhos tentados),
  `ChamadaNativaException`, `OperacaoNaoSuportadaException` -- em vez de codigos de
  retorno.
- `Capacidades` / `OperacaoSdk` -- o que existe em cada plataforma, consultavel em tempo
  de execucao. Operacao ausente lanca; operacao degradada funciona e carrega a ressalva.

### Codificacao de versao

`versao()` devolve `String` e e a unica representacao tratada como verdade. O inteiro
por tras vem em codificacoes **diferentes** por plataforma -- `15000` no desktop para a
versao 01.50.00, a constante crua no Android -- e cada implementacao decodifica a sua.
`versaoBruta()` existe para diagnostico; nao compare esse numero entre plataformas.

### Fora do escopo desta versao

- `EmiteDocumentoJSON`, por nao existir na fachada Android.
- Impressao, SAT/MFE, relatorios de pendentes, sequenciais e servicos -- as demais
  funcoes das 46 da ABI.
- Apelidos em espanhol e ingles da ABI: a API Dart tem um nome por operacao.
- `InsereParametrosEmissao`, depreciada.
- `AtualizaAgora`, exposta na ABI nativa mas ainda sem ligacao Dart.
- iOS, macOS e web.
