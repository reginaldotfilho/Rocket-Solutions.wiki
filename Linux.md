# Início

Para este projeto, definimos o domínio/identificação do servidor como **SRV-Rocket**. Essa nomenclatura será utilizada como referência ao ambiente durante a configuração e administração do sistema.

---

#  Instalação e Configuração do Linux Logo

O **Linux Logo** é uma ferramenta simples que exibe informações do sistema e uma representação visual da distribuição Linux durante o login em terminais locais.

## Instalação

Atualize a lista de pacotes e instale o pacote `linuxlogo`:

```bash
apt install linuxlogo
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


# Acesso à Internet Linux

### Passo a passo

1.  ```cd /etc```
2. Com ```ls```, procure por ```network```
3. Criar um Backup do diretorio **interfaces** ```cp interfaces interfaces.bkp```
4. Entrar no Nano interfaces (editor de texto de diretorio) e editar para receber internet
```bash
# LAN (Gateway)
allow-hotplug enp0s8
iface enp0s8 inet static
address 192.168.101.10/24
```
5. Após isso de ```CRTL + O``` para Salvar o script, logo após de ```ENTER``` e aperte ```CRTL + x``` para sair do editor de texto.
6. para dar um restart no adaptador ```systemctl restart networking```

# Instalação e Configuração do DNS

1. Para instalarmos o DNS usamos o comando ```apt install dnsmaq```
2. Vá para ```/etc```
3. Use o Comando ``` mv dnsmasq.conf dnsmasq.conf.bkp``` para renomear par backup
4. Agora entre no diretorio do DNS ``` nano dnsmasq.conf```
5. Dentro do Script escreva:

```bash
#LAN
interface=enp0s8
bind-interfaces

#DNS
listen-addrress=192.168.10.101
server=8.8.8.8
server=8.8.4.4
cache-size=1000
```

6. Para restart use o comando ```systemctl restart dnsmasq```



