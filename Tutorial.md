## 1 - Download e Instalação
Para instalar o MAUI-PT, clique no botão verde "Clone or Download" na página inicial e em "Download ZIP". Extraia o arquivo no diretório de sua escolha.<br/><br/>
![1](https://user-images.githubusercontent.com/44070986/64252518-91332880-cef1-11e9-92d2-db047560615f.png)
### 1.1 Instalação No Eclipse (Maven)
Para gerar um .jar com o Maven, clique com o botão direito no projeto, Run As → Maven Install. Certifique-se que possui o JDK instalado e selecionado pelo Eclipse em Window → Preferences → Installed JREs.

## 2 - Execução
O MAUI-PT é executado por linhas de comando. A pasta ".../maui-pt/data" contém arquivos .bat de exemplo para a execução do programa.

### 2.1 - Executando sem argumentos (execução de exemplo)
**AVISO:** Todos os caminhos são relativos à localização do arquivo .bat, que deve ser mantido na pasta "data" juntamente com os diretórios de dados. <br/> <br/>
O arquivo "run_no_args.bat" contém o seguinte comando: <br/> <br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar`<br/> <br/>
Ele executa o programa sem argumentos, que por padrão mostra uma tela com opções de exemplo: <br/> <br/>
![Sem título](https://user-images.githubusercontent.com/44070986/63589831-863ad880-c580-11e9-81e3-5b7f2893f882.png) <br/> <br/>
1 - Treina um novo modelo de indexação automática. <br/>
2 - Testa o extrator de tópicos em um diretório de arquivos e imprime sua eficiência. <br/>
3 - Executa o extrator em um arquivo de texto. <br/>
Cada passo também pode ser executado de forma manual e especificando os arquivos e diretórios a serem analisados, como veremos a seguir:

### 2.2 - Comando train
O arquivo "train.bat" contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar train -l docs\train30 -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -o 2 -i pt` <br/><br/>
Este comando executa o programa no modo de treino com os seguintes argumentos: <br/><br/>
`-l` - Indica o caminho do diretório de documentos a serem utilizados no treino do modelo. <br/><br/>
`-m` - Define o caminho e o nome do arquivo onde será armazenado o modelo. <br/><br/>
`-v` - Indica o caminho e o nome do arquivo do vocabulário controlado. <br/><br/>
`-f` - Indica o formato do arquivo do vocabulário. <br/><br/>
`-o` - Define a quantidade mínima de vezes que uma frase deve ocorrer (padrão: 2). <br/><br/>
`-i` - Indica o idioma dos documentos. <br/><br/>
O modelo é criado buscando palavras-chave nos documentos e comparando com os arquivos .key, que contém os tópicos manualmente escolhidos para cada documento. Também pode ser adicionado um vocabulário controlado para aumentar a performance. <br/><br/>

### 2.3 - Comando test
Com o modelo construído, podemos testá-lo usando o arquivo "test.bat", que contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar test -l docs\test60 -m models\testmodel -v  vocabulary\TBCI-SKOS_pt.rdf -f skos -i pt` <br/><br/>
Este comando testa o extrator de tópicos em um diretório contendo arquivos .txt e .key, que extrai palavras-chave e as compara com as manualmente escolhidas do documento, medindo sua precisão e média de acerto. <br/>

### 2.4 - Comando run
Para executar o extrator de tópicos, abra o arquivo "run.bat", que contém o comando a seguir: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar run -l docs\test_custom\PLN.txt -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -i pt` <br/><br/>
executa o programa em um arquivo de texto e extrai suas palavras-chave, mostrando a probabilidade de acerto. É importante lembrar que não deve ser executado no diretório de treinamento do modelo, pois o mesmo foi usado como base.