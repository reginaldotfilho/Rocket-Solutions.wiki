# Início

Implantação e configuração do Windows Server para utilização na infraestrutura da Rocket Solutions.

---

## Configuração Inicial

### Nome do Servidor

1. Abrir o Gerenciador do Servidor.
2. Acessar Servidor Local.
3. Alterar o nome do computador para SRV-Rocket.
4. Reiniciar o servidor para aplicar as alterações.

### Agrupamento NIC

Criado para unificar as duas interfaces de rede do servidor.

1. Abrir o Gerenciador do Servidor.
2. Acessar Servidor Local.
3. Selecionar Agrupamento NIC.
4. Criar um novo agrupamento.
5. Definir o nome RocketNIC.
6. Selecionar as duas interfaces de rede disponíveis.
7. Configurar o modo de balanceamento Hash de Endereço.
8. Aplicar as configurações.

<img width="906" height="484" alt="NIC" src="https://github.com/user-attachments/assets/f56076bc-cc6b-4580-a19c-6f813b865409" />

---

## Serviço DNS

Abrir o Gerenciador do servidor para a instalação da função Servidor DNS.

### Encaminhadores DNS

1. Abrir o Gerenciador DNS.
2. Selecionar o servidor SRV-Rocket.
3. Abrir as propriedades do servidor.
4. Acessar a guia Encaminhadores.
5. Adicionar o endereço do gateway (`192.168.10.1`) configurado na rede.
6. Desmarcar a opção Usar dicas raiz se nenhum encaminhador estiver disponível.
7. Aplicar as alterações.

### Testes de Conectividade

Foram realizados testes para validar o funcionamento da rede e do serviço DNS.

- Ping para o gateway.
- Teste de resolução DNS.
- Teste de conectividade com a Internet.
- Acesso a páginas web pelo navegador.

<img width="682" height="623" alt="Pings" src="https://github.com/user-attachments/assets/d3f4b1c9-117a-4704-95a3-a89c2044d081" />

---

## Acesso Remoto

Foi realizado o teste de acesso remoto ao servidor Debian utilizando o software PuTTY através do protocolo SSH.

1. Realizar o download do PuTTY.
2. Abrir o programa.
3. Informar o endereço IP do servidor Debian (`192.168.10.1`).
4. Informar o usuário do sistema.
5. Informar o usuário root com comando `su`.
6. Acessar o terminal com privilégios administrativos.

<img width="660" height="417" alt="putty" src="https://github.com/user-attachments/assets/c3beec8c-477e-4a53-b970-b81539a28abf" />

---

## Active Directory Domain Services (AD DS)

Abrir o Gerenciador do servidor para a instalação da função AD DS, promovendo o servidor SRV-Rocket a Controlador de Domínio da infraestrutura da Rocket Solutions.

### Promoção a Controlador de Domínio

1. Selecionar a notificação de pós-implantação.
2. Promover o servidor a Controlador de Domínio.
3. Criar uma nova floresta.
4. Definir o nome do domínio `rocket.tec`.
5. Configurar a senha do modo de restauração.
6. Concluir o assistente de configuração.
7. Reiniciar o servidor.

<img width="100%" src="https://github.com/user-attachments/assets/4c165314-c1d7-4d33-a048-c0e9d21742a8" />

---

## Serviço DHCP

Abrir o Gerenciador do Servidor para a instalação da função Servidor DHCP, responsável pela distribuição automática de endereços IP aos dispositivos da rede.

### Configuração do Escopo

- Faixa de distribuição: `192.168.10.100 – 192.168.10.199`
- Gateway: `192.168.10.1` (Firewall)
- Domínio: `rocket.tec` (obtido automáticamente)
- DNS: `192.168.10.10` (obtido automáticamente)

Ao final, deve-se ativar o escopo para serviço funcionar.

### Teste de Distribuição

Foi realizado um teste de obtenção automática de endereço IP através do DHCP, validando a comunicação entre o cliente e o servidor DHCP.

<img width="75%" src="https://github.com/user-attachments/assets/2ad26a91-bee0-4a1b-b977-f5a5ed21ad98" />

---

## Bloqueio de Domínios por DNS

Implementação de uma política de bloqueio de acesso a sites utilizando o serviço DNS do Windows Server.

### Criação da Zona DNS

Foi criada uma zona DNS para interceptar a resolução do domínio que será bloqueado.

**Procedimento**

1. Abrir o Gerenciador DNS.
2. Acessar Zonas de Pesquisa Direta.
3. Criar uma Nova Zona
4. Exemplo passo a passo do assistente:

1º Passo  
<img width="505" height="390" alt="primeira tela" src="https://github.com/user-attachments/assets/dcc3a6db-bc11-419e-b8ff-1b0bc8796982" />

2º Passo  
<img width="505" height="393" alt="Tela2" src="https://github.com/user-attachments/assets/a4a1ead8-72cb-4872-97a7-e58adf5e2f2f" />

3º Passo  
<img width="504" height="388" alt="tela3" src="https://github.com/user-attachments/assets/2a6f42f3-38dc-406a-9f9b-1841b3894ca5" />

4º Passo  
<img width="508" height="390" alt="tela4" src="https://github.com/user-attachments/assets/c6d5601d-add0-4fc0-9f5f-e173aa783523" />

5. Concluir o assistente

### Configuração dos Registros

Após a criação da zona, foram adicionados registros apontando para o servidor responsável por exibir a página de bloqueio.

1. Acessar a zona criada
2. Criar Novo Host (A ou AAAA)...
3. Um deixado em branco e outro com `www`
4. Levar o registro ao IP do servidor

<img width="336" height="348" alt="zona1" src="https://github.com/user-attachments/assets/ba5af8db-236d-42b0-9d7e-2db9c43f25db" />

5. Concluir o host

Exemplos dos registros criados:

- `instagram.com`
- `www.instagram.com`

Ambos apontando para: `192.168.10.10`.

<img width="673" height="513" alt="VisaoGeral" src="https://github.com/user-attachments/assets/8124b391-20d5-42f5-b936-574cae970c54" />

---

## Unidades Organizacionais (OUs)

Foram criadas OUs para representar os setores da empresa:

- Recepção
- Administrativo
- Financeiro
- Marketing
- Suporte Técnico
- Gerência

<img width="532" height="481" alt="OU&#39;s" src="https://github.com/user-attachments/assets/797b808d-11bd-42a4-92a7-ae8a4ac74778" />

---

## Estrutura de Compartilhamentos

Foi criada uma pasta base no servidor para armazenamento dos arquivos corporativos.

A partir dela, foram criadas pastas específicas para cada setor, permitindo a separação dos dados e o controle de acesso.

### Estrutura

- Compartilhado

<img width="771" height="486" alt="pastas" src="https://github.com/user-attachments/assets/8626ac21-90fe-4a22-ae2b-616f8520784a" />

---

## Políticas de Grupo (GPOs)

Foram implementadas políticas de grupo para padronização do ambiente corporativo e controle de acesso dos usuários.

### Políticas Gerais

Exemplos de políticas aplicadas:

<img width="100%" src="https://github.com/user-attachments/assets/b32e7c4d-8fb3-474c-a8c7-cd644a4aa3ef" />

### Políticas por Setor

Além das políticas gerais, foram aplicadas configurações específicas conforme a necessidade de cada setor.

Exemplos:

- Recepção: restrições administrativas.
- Financeiro: controle de dispositivos removíveis.
- Suporte Técnico: permissões ampliadas para manutenção.
- Gerência: acesso aos recursos exclusivos do setor.