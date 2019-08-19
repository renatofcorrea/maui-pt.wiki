## 1 - Instalação
Para instalar o MAUI-PT, clique no botão verde "Clone or Download" na página inicial e em "Download ZIP". Extraia o arquivo no diretório de sua escolha.
<br/>
## 2 - Execução
O MAUI-PT é executado por linhas de comando. A pasta ".../maui-pt/data" contém arquivos .bat de exemplo para a execução do programa.
#### 2.1 - Executando sem argumentos (execução de exemplo)
O arquivo "run_no_args.bat" contém o seguinte comando: <br/> <br/>
`java -Dfile.encoding=UTF-8 -jar C:\Users\PC1\git\maui-pt\target\maui.jar`<br/> <br/>
Ele executa o programa sem argumentos, que por padrão mostra uma tela com opções de exemplo: <br/> <br/>
![image](https://user-images.githubusercontent.com/44070986/63268724-351ea200-c26b-11e9-826c-9ac8b6ef42ae.png) <br/> <br/>
1 - Treina um novo modelo de indexação automática. <br/>
2 - Testa o extrator de tópicos em um diretório de arquivos e imprime sua eficiência. <br/>
3 - Executa o extrator em um arquivo de texto. <br/>
Cada passo também pode ser executado de forma manual e especificando os arquivos e diretórios a serem analisados, como veremos a seguir:
#### 2.2 - Comando train
O arquivo "train.bat" contém o seguinte comando: <br/> <br/>
`java -Dfile.encoding=UTF-8 -jar C:\Users\PC1\git\maui-pt\target\maui.jar train -l docs\train30 -m models\testmodel -v vocabulary\TBCI-SKOS_pt.rdf.gz -f skos -o 2 -i pt` <br/> <br/>
Este comando executa o programa no modo de treino com os seguintes argumentos: <br/>
`-l` - Indica o caminho do diretório de documentos a serem utilizados no treino do modelo. <br/>
`-m` - Indica o caminho e o nome do arquivo onde será armazenado o modelo. <br/>
`-v` - Indica o caminho e o nome do arquivo do vocabulário controlado. <br/>
**AVISO:** Todos os caminhos são relativos à localização do arquivo.bat, que deve ser mantido na pasta "data" juntamente com os diretórios de dados.