Para quem necessitar modificar o código fonte e  construir o arquivo .jar, seguem os passos para realizar a construção por meio do Eclipse usando o Maven:
* Na página inicial, clique no botão verde "Clone or Download" e copie o endereço URI.
* Importe o projeto do git para o Eclipse (File -> Import -> Projects from Git -> Clone URI).
* Instale o [M2Eclipse](https://www.eclipse.org/m2e/).
* Clique com o botão direito no projeto, Run As → Maven Install. <BR/>
Caso apresente erro, certifique-se de que possui o JDK instalado e selecionado pelo Eclipse em Window → Preferences → Installed JREs.