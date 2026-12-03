# Auditoria de autenticação com Kali Linux e Medusa

Projeto prático do desafio da DIO. Foram utilizados ambientes vulneráveis para estudar reconhecimento de serviços, testes de autenticação e medidas de prevenção.

## Objetivos

- Identificar portas e serviços com Nmap.
- Praticar testes de autenticação com Medusa em FTP, HTTP/DVWA e SMB.
- Conhecer a enumeração de informações com enum4linux e smbclient.
- Registrar resultados e recomendações de segurança.

## Ambiente

Kali Linux, Metasploitable 2 e DVWA, executados em máquinas virtuais no VirtualBox.

**Rede utilizada:** completar com o modo configurado no VirtualBox (Host-only, NAT ou outro).

**Ferramentas:** Nmap, Medusa, enum4linux e smbclient.

## Procedimentos

### 1. Reconhecimento

Foi verificada a conectividade com `ping` e identificadas portas e versões de serviços com Nmap:

```bash
ping -c 3 192.168.56.103
nmap -sV -p 21,22,80,445,139 192.168.56.103
```

Foram identificados serviços como FTP, SSH, HTTP e SMB.

### 2. FTP

Foi feita uma tentativa manual de conexão e, depois, um teste automatizado com listas de laboratório:

```bash
medusa -h 192.168.56.103 -U users.txt -P pass.txt -M ftp -t 6
```

O resultado registrado identificou uma autenticação aceita, validada posteriormente com uma conexão FTP. As capturas publicadas ocultam os valores das credenciais.

### 3. DVWA

O DVWA foi utilizado para estudar a autenticação web em dois níveis de segurança: **High e Low**. Primeiro foi realizado o teste com o nível High; depois, o nível foi alterado para Low para observar a diferença no comportamento da aplicação. Os níveis Medium e Impossible não foram utilizados neste projeto.

**Limitação registrada:** uma das execuções do Medusa apresentou avisos de parâmetros/métodos inválidos. Esses avisos, isoladamente, não comprovam que o teste automatizado no formulário foi concluído com sucesso. A página de login do DVWA foi acessada; as capturas da pasta `images` documentam as etapas realizadas.

### 4. SMB

Foram realizadas enumeração de usuários/grupos com enum4linux, consulta de compartilhamentos com smbclient e tentativas de autenticação com Medusa:

```bash
medusa -h 192.168.56.103 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
smbclient -L //192.168.56.103 -U msfadmin
```

**Nota:** o comando registrado utiliza uma lista de usuários e várias senhas. Por isso, esta execução é descrita como teste automatizado de autenticação SMB; para classificá-la especificamente como *password spraying*, é necessário demonstrar uma mesma senha testada contra várias contas.

## Aprendizados e prevenção

A atividade mostrou a importância de verificar conectividade e portas antes dos testes e de interpretar corretamente erros de conexão e autenticação. Para reduzir riscos, recomenda-se usar senhas fortes e exclusivas, MFA, limites e atrasos entre tentativas, monitoramento de falhas de login, restrição de acesso a FTP/SMB e atualização dos sistemas.

## Evidências

As capturas estão na pasta [`images/`](images/), organizadas por etapa. Informações de credenciais, nome do computador e endereços MAC foram ocultadas nas cópias destinadas à publicação. As capturas dos testes DVWA devem corresponder somente aos níveis Low e High, que foram utilizados nesta atividade.

## Referências

- [Kali Linux](https://www.kali.org/) · [Medusa](https://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/) · [DVWA](https://github.com/digininja/DVWA)
- [enum4linux](https://github.com/CiscoCXSecurity/enum4linux) · [Samba](https://www.samba.org/)

---

Projeto realizado para fins educacionais, em laboratório controlado e autorizado.
