## Instalação
(nada aqui ainda)
## Comandos
O MAUI-PT suporta execução por linhas de comando. Atualmente, ao iniciar o programa sem argumentos, é executado por padrão um exemplo usando documentos de teste em português. Os comandos aceitos são os seguintes:<br/>

`train`: Treina um modelo de indexação automática usando um diretório de arquivos em .txt. Pode ser adicionado um vocabulário controlado ou uma lista de [palavras vazias](https://pt.wikipedia.org/wiki/Palavra_vazia).<br/>
`test`: Executa o programa em um diretório contendo arquivos .txt e palavras-chave em arquivos .key para avaliar a qualidade do modelo de indexação.<br/>
`run`: Executa o programa em um diretório, arquivo de texto ou String. <br/>

### Parâmetros
`-l`: **Documentos**: Especifica o caminho do diretório contendo os documentos a serem acessados.<br/>

`-m`: **Modelo**: Especifica o caminho para o arquivo do modelo de indexação.<br/>

`-v`: **Vocabulário**: Especifica o caminho para o arquivo do vocabulário controlado.<br/>

`-f`: **Formato do Vocabulário**: Especifica o formato do arquivo do vocabulário (.txt ou .skos).<br/>

`-i`: **Idioma**: Especifica o idioma do documento (en, es, de, fr ou pt).<br/>

`-e`: **Codificação**: Especifica a codificação de caracteres.<br/>

`-n`: **Número de Frases**: Especifica o número de frases na saída do programa (padrão: 5).<br/>

`-t`: **Stemmer**: Especifica o nome da classe implementando o stemmer desejado (padrão: SremovalStemmer).<br/>

`-s`: **Stopwords**: Especifica o nome da classe implementando as palavras vazias (padrão: StopwordsEnglish).<br/>

`-z`: **Usar Serialização**: Se esta opção for usada, o vocabulário é serializado para agilizar a utilização.<br/>

`-g`: Cria dicionários globais do conjunto de teste.<br/>

`-a`:<br/>

`-c`:<br/>

**OBS:** No MAUI-PT, ao receber o idioma = pt, são definidos por padrão o stemmer como PortugueseStemmer e a stopwords como StopwordsPortuguese, ignorando outras classes recebidas.