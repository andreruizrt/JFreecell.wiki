Ferramenta de Code-Style (Uncrustify)

Versões do Tutorial:
```
- Versão Uncrustify 0.77.1
- Versão IntelliJ IDEA 2023.3 (Community Edition)
	- Runtime version: 17.0.9+7-b1087.7 amd64
	- Non-Bundled Plugins:
		- org.jetbrains.uncrustify (0.2)
	- Linux 6.2.0-37-generic
```
A ferramenta que é utilizada para code-style é o Uncrustify. Esse tutorial vai utilizar de base a versão 0.77.1
Para que a ferramenta funcione é necessário um arquivo de configuração com os padrões. 
O arquivo uncrustify.cfg deve ser configurado a IDE para que ao acionar a identação de código os padrões sejam carregados. Esse arquivo está localizado na raíz do projeto.

**[Arquivo de configuração](https://github.com/kielsonzinn/JFreecell/blob/main/uncrustify.cfg)**

Para utilizar a ferramenta em distribuições baseadas em Debian, como o Ubuntu (Linux), deve ser feita a instalação por meio do gerenciador de pacotes com o comando abaixo:

```bash
sudo apt install uncrustify
```

Esse manual vai exemplificar como configurar a ferramenta na IDE IntelliJ em inglês:

Vá em Settings > Tools > Uncrustify

Em Executable adicione o caminho para a ferramenta:

![bin_path_uncrustify](https://github.com/andreruizrt/JFreecell/assets/36556771/e77322df-234e-413e-a4b9-800b67dc37c6)

No Configuration file:

```
[CAMINHO_PROJETO]/JFreecell/uncrustify.cfg
```
obs: CAMINHO_PROJETO deve ser substituído para o local em que o projeto foi colocado.

Aplicar e OK

#### Futuras Mudanças no Padrão
É possível aplicar modificações no padrão do code-style diretamente pela IDE IntelliJ 

```
Settings > Code Style > Java
```

Nele é possível modificar o modelo utilizado pelo uncrustify.
