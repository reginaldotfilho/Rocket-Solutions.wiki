# Início

Para este projeto, definimos o domínio/identificação do servidor como **SRV-Rocket**. Essa nomenclatura será utilizada como referência ao ambiente durante a configuração e administração do sistema.

---

#  Instalação e Configuração do Linux Logo

O **Linux Logo** é uma ferramenta simples que exibe informações do sistema e uma representação visual da distribuição Linux durante o login em terminais locais.

## Instalação

Atualize a lista de pacotes e instale o pacote `linuxlogo`:

```bash
apt install linuxlogo

<img width="712" height="483" alt="image" src="https://github.com/user-attachments/assets/eb730d19-1230-4580-9b25-16e7bf2a8548" />


```
# Configuração

Após a instalação, configure a exibição automática das informações do sistema na tela de login editando o arquivo /etc/issue.

Execute o comando abaixo:

```bash
cat issue linuxlogo > issue
```
<p> Observação: Dependendo da distribuição Linux utilizada, pode ser necessário ajustar o comando ou editar manualmente o arquivo /etc/issue para incluir a saída do linuxlogo.

# Resultado
<img width="712" height="483" alt="image" src="https://github.com/user-attachments/assets/79c66f96-6621-4557-b90f-bd256bf1b8e2" />

