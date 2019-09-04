## 1. Arquivos de Exemplo
O MAUI-PT pode ser executado por linhas de comando (como o cmd do Windows). A pasta ".../maui-pt/data" contém os arquivos que serão utilizados neste tutorial:<br/><br/>
![2](https://user-images.githubusercontent.com/44070986/64254011-e02e8d00-cef4-11e9-96de-521837a00aee.png) <br/><br/>
![3](https://user-images.githubusercontent.com/44070986/64254134-2257ce80-cef5-11e9-948a-9b64a6789b74.png)


## 2. Utilização sem argumentos (execução de exemplo)
**AVISO:** Não mover os arquivos .bat, pois os caminhos estão relativos à sua localização. <br/><br/>
O arquivo "run_no_args.bat" contém o seguinte comando: <br/> <br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar`<br/> <br/>
Ele executa o programa sem argumentos, que por padrão mostra uma tela com opções de exemplo: <br/> <br/>
![4](https://user-images.githubusercontent.com/44070986/64254440-c93c6a80-cef5-11e9-87f4-09a5f4604e68.png) <br/><br/>
1 - Treina um novo modelo de indexação automática. <br/>
2 - Testa o extrator de tópicos em um diretório de arquivos e iforma sua eficiência. <br/>
3 - Executa o extrator em um arquivo de texto. <br/>
4 - Realiza um teste estruturado de todos os modelos disponíveis. <br/>
Cada passo também pode ser executado de forma manual e especificando os arquivos e diretórios a serem analisados, como veremos a seguir:

## 3. Utilização com argumentos
### 3.1 - Comando train
O arquivo "train.bat" contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar train -l docs\train30 -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -o 2 -i pt` <br/><br/>
Este comando executa o programa no modo de treino com os seguintes argumentos: <br/><br/>
`-l` - Indica o caminho do diretório de documentos a serem utilizados no treino do modelo. <br/><br/>
`-m` - Define o caminho e o nome do arquivo onde será armazenado o modelo. <br/><br/>
`-v` - Indica o caminho e o nome do arquivo do vocabulário controlado. <br/><br/>
`-f` - Indica o formato do arquivo do vocabulário. <br/><br/>
`-o` - Define a quantidade mínima de vezes que uma frase deve ocorrer (padrão: 2). <br/><br/>
`-i` - Indica o idioma dos documentos. <br/><br/>
O modelo é criado buscando palavras-chave nos documentos e comparando com palavras-chave escolhidas previamente nos arquivos .key. Também pode ser adicionado um vocabulário controlado para aumentar a performance. <br/><br/>

### 3.2 - Comando test
Com o modelo construído, podemos testá-lo usando o arquivo "test.bat", que contém o seguinte comando: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar test -l docs\test60 -m models\testmodel -v  vocabulary\TBCI-SKOS_pt.rdf -f skos -i pt` <br/><br/>
Este comando executa o extrator de tópicos em um diretório contendo arquivos .txt e .key, que extrai palavras-chave e as compara com as manualmente escolhidas, medindo sua precisão e média de acerto. <br/>

### 3.3 - Comando run
O arquivo "run.bat", contém o comando a seguir: <br/><br/>
`java -Dfile.encoding=UTF-8 -jar ..\target\maui.jar run -l docs\test_custom\PLN.txt -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -i pt` <br/><br/>
Ele executa o programa em um arquivo de texto e extrai suas palavras-chave, mostrando a probabilidade de acerto. É importante lembrar que não deve ser executado no diretório de treinamento do modelo, pois o mesmo foi usado como base.