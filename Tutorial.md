Após a [instalação](https://github.com/renatofcorrea/maui-pt/wiki/Instalação) do MAUI, você poderá utilizá-lo diretamente por meio de comandos no cmd do Windows ou executando arquivos em lote contendo comandos.

## 1. Arquivos de Exemplo
O MAUI-PT disponibiliza arquivos em lote contendo linhas de comando que demonstram os principais usos do software.
Os arquivos .bat não devem ser movidos, pois os caminhos dos diretórios e arquivos estão relativos à sua localização. <br/><br/>
Localize e abra a pasta "/maui-pt-master/data" que contém os arquivos que serão utilizados neste tutorial:<br/><br/>
![5](https://user-images.githubusercontent.com/44070986/64259318-3c96aa00-ceff-11e9-9c71-e368a4c92d7c.png)

## 2. Utilização sem argumentos (execução de exemplo)
O arquivo "run_no_args.bat" contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui-pt.jar`<br/><br/>
Ele executa o programa sem argumentos, que por padrão mostra uma tela com opções de exemplo: <br/><br/>
![7](https://user-images.githubusercontent.com/44070986/64265470-56d58580-cf09-11e9-933d-0e570bfe0ad3.png)<br/><br/>
1 - Treina um novo modelo de indexação automática. <br/>
2 - Testa o extrator de tópicos em um diretório de arquivos e informa sua eficiência. <br/>
3 - Executa o extrator em um arquivo de texto. <br/>
4 - Realiza um teste estruturado de todos os modelos disponíveis. <br/><br/>
De forma alternativa, cada passo também pode ser executado de forma manual e especificando os arquivos e diretórios a serem analisados, como veremos na seção "Utilização com argumentos".

## 3. Utilização com argumentos
### 3.1 - Comando train
O arquivo em lote "train.bat" executa o comando "train", que cria um modelo de indexação automática buscando palavras-chave nos documentos e comparando com palavras-chave escolhidas previamente nos arquivos .key. Também pode ser adicionado um vocabulário controlado para aumentar a performance. <br/><br/>
O arquivo contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui-pt.jar train -l docs\corpusci\full_texts\train30 -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf -f skos -o 2 -i pt` <br/><br/>
Este comando executa o programa no modo de treino com os seguintes argumentos: <br/><br/>
`-l` - Indica o caminho do diretório de documentos a serem utilizados no treino do modelo. <br/><br/>
`-m` - Define o caminho e o nome do arquivo onde será armazenado o modelo. <br/><br/>
`-v` - Indica o caminho e o nome do arquivo do vocabulário controlado. <br/><br/>
`-f` - Indica o formato do arquivo do vocabulário. <br/><br/>
`-o` - Define a quantidade mínima de vezes que uma frase deve ocorrer (padrão: 2). <br/><br/>
`-i` - Indica o idioma dos documentos. <br/><br/>

### 3.2 - Comando test
O arquivo em lote "test.bat" executa o comando "test", que executa o extrator de tópicos em um diretório contendo arquivos .txt e .key, extraindo as palavras-chave e as comparando com as manualmente escolhidas, medindo sua precisão, revocação, medida F e média do número de palavras-chave encontradas. <br/><br/>
O arquivo contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui-pt.jar test -l docs\corpusci\full_texts\test30 -m models\testmodel -v  vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -i pt` <br/><br/>

### 3.3 - Comando run
O arquivo em lote "run.bat", contém o comando "run", que executa o programa em um arquivo de texto e extrai suas palavras-chave, mostrando a probabilidade de acerto. É importante lembrar que não deve ser executado no diretório de treinamento do modelo, pois o mesmo foi usado como base.: <br/><br/>
O arquivo contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui-pt.jar run -l docs\corpusci\full_texts\test30\Artigo31.txt -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -i pt` <br/><br/>
