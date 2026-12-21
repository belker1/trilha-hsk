# Hospedagem do Trilha HSK

Este documento registra como o app foi publicado até aqui e o roteiro para hospedá-lo num servidor Proxmox na rede local.

- [Situação atual](#situação-atual)
- [Parte 1: o que já foi feito](#parte-1-o-que-já-foi-feito)
- [Parte 2: servidor Proxmox (próximos passos)](#parte-2-servidor-proxmox-próximos-passos)
- [Parte 3: depois que estiver no ar](#parte-3-depois-que-estiver-no-ar)
- [Checklist](#checklist)

## Situação atual

| Onde | Endereço | Onde o progresso fica salvo | Estado |
|---|---|---|---|
| Claude (artifact) | https://claude.ai/artifact/9eN1KSbWyM9C1cQfjfGD6c | conta do Claude | no ar |
| GitHub Pages | https://belker1.github.io/trilha-hsk/ | navegador (`localStorage`) | no ar |
| Proxmox (rede local) | a definir, ex.: `https://web.<sua-rede>.ts.net` | navegador (`localStorage`) | a fazer |

O app é uma página estática: um único `index.html`, sem build e sem servidor de aplicação. Qualquer servidor de arquivos consegue hospedá-lo.

Dois pontos valem para qualquer hospedagem fora do Claude:

- **O progresso não migra entre endereços.** Ele fica no `localStorage`, que o navegador separa por endereço do site. Cada endereço novo começa do zero.
- **O microfone exige HTTPS.** Num endereço `http://` comum (como `http://192.168.x.x`), o navegador bloqueia o microfone e a pronúncia passa a ser por autoavaliação. A exceção é `localhost`.

## Parte 1: o que já foi feito

1. **App criado** como artifact no Claude, com o progresso salvo na conta do Claude.
2. **Repositório criado**: `belker1/trilha-hsk`, inicialmente privado.
3. **Código enviado** ao ramo `main`: `index.html`, `README.md` e `.nojekyll`. Este último faz o GitHub servir os arquivos como estão, sem processá-los com o Jekyll.
4. **Repositório tornado público**: no plano gratuito, o GitHub Pages só funciona em repositórios públicos. O caminho é *Settings → General → Danger Zone → Change visibility*.
5. **GitHub Pages ativado**: *Settings → Pages → Deploy from a branch*, ramo `main`, pasta `/ (root)`.
6. **Primeira publicação disparada**: depois de ativado, o Pages respondeu 404 até um novo commit ser enviado ao `main`. Um commit vazio resolveu:
   ```bash
   git commit --allow-empty -m "Dispara a publicação do GitHub Pages" && git push origin main
   ```
7. **Publicação conferida**: o arquivo servido em `belker1.github.io/trilha-hsk/` é idêntico ao do repositório, e o app abre e salva o plano sem erros.

Daqui em diante, cada envio ao `main` atualiza o GitHub Pages sozinho em um ou dois minutos.

## Parte 2: servidor Proxmox (próximos passos)

### 2.1 Preparar o notebook (host Proxmox)

- Use **cabo de rede**. A ponte de rede do Proxmox (`vmbr0`) não funciona bem por Wi-Fi.
- Impeça a suspensão ao fechar a tampa. Em `/etc/systemd/logind.conf`, defina:
  ```
  HandleLidSwitch=ignore
  HandleLidSwitchExternalPower=ignore
  ```
  Depois aplique:
  ```bash
  systemctl restart systemd-logind
  ```
- No roteador, reserve um IP fixo para o próprio Proxmox.

### 2.2 Dimensionamento

| Recurso | VM | Contêiner LXC (mais leve) |
|---|---|---|
| CPU | 1 vCPU, tipo `host` | 1 núcleo |
| RAM | 1 GB | 512 MB |
| Disco | 16 GB | 8 GB |
| Sistema | Debian 13 (ou 12), só com servidor SSH | modelo Debian 13 (ou 12) |

Para sites estáticos, um LXC (*Create CT*) basta e sobe em segundos. Os passos a partir de 2.4 são os mesmos nos dois casos. Uma VM isola mais e é a escolha se você quiser rodar Docker sem ajustes extras.

### 2.3 Criar a VM e instalar o Debian

1. *local → ISO Images → Download from URL*: cole o link da ISO *netinst* do Debian 13 (ou 12), que fica em debian.org. Os passos abaixo valem para as duas versões; o servidor atual usa o Debian 13 (trixie).
2. *Create VM*:
   - **General**: nome `web`.
   - **OS**: a ISO do Debian.
   - **System**: marque **QEMU Agent**.
   - **Disks**: 16 GB; ligue *Discard* se o disco for SSD.
   - **CPU / Memory**: conforme a tabela acima.
   - **Network**: `vmbr0`, modelo VirtIO.
3. Na instalação do Debian, desmarque o ambiente gráfico e marque **SSH server** e **standard system utilities**. Anote a senha de root num lugar seguro.
4. No roteador, reserve um IP fixo (reserva de DHCP) para a VM.

### 2.4 Usuário com sudo e acesso SSH por chave

Na VM, como root (troque `seunome`):

```bash
apt install -y sudo
```
```bash
adduser seunome
```
```bash
usermod -aG sudo seunome
```

No seu computador, crie uma chave (se ainda não tiver) e copie-a para a VM:

```bash
ssh-keygen -t ed25519
```
```bash
ssh-copy-id seunome@IP-da-VM
```

No Windows, sem `ssh-copy-id`, use o PowerShell:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh seunome@IP-da-VM "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**Teste antes de bloquear qualquer coisa**, com a sessão de root ainda aberta. Num terminal novo:

```bash
ssh seunome@IP-da-VM
```
```bash
sudo whoami
```

A resposta deve ser `root`. Só então bloqueie o root e o login por senha no SSH. Crie `/etc/ssh/sshd_config.d/10-seguranca.conf` com:

```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers seunome
```

Valide (sem mensagem = tudo certo) e aplique:

```bash
sudo sshd -t
```
```bash
sudo systemctl reload ssh
```

Abra outro terminal e confirme que ainda entra com `ssh seunome@IP-da-VM` antes de fechar a sessão antiga.

Para virar root: `sudo comando` para um comando só, ou `sudo -i` para um shell de root (`exit` para voltar).

Se perder o acesso por SSH, use *VM → Console* no Proxmox, que não passa pelo SSH, e entre como root com a senha da instalação.

### 2.5 Preparar o sistema

```bash
sudo apt update && sudo apt full-upgrade -y && sudo apt install -y qemu-guest-agent curl git caddy unattended-upgrades
```

O `curl` é necessário para instalar o Tailscale no passo 2.8; a instalação mínima do Debian não o inclui. O `unattended-upgrades` instala as atualizações de segurança automaticamente. Num LXC, o `qemu-guest-agent` não é necessário.

### 2.6 Baixar o app

```bash
sudo git clone https://github.com/belker1/trilha-hsk.git /var/www/trilha-hsk
```

### 2.7 Servir com o Caddy

Substitua o conteúdo de `/etc/caddy/Caddyfile` por:

```
:80 {
	root * /var/www/trilha-hsk
	file_server
	encode gzip
}
```

Recarregue:

```bash
sudo systemctl reload caddy
```

Confira se o app está sendo servido. A resposta deve começar com `HTTP/1.1 200 OK`:

```bash
curl -I http://localhost
```

Em `http://IP-da-VM` o app já funciona na rede local, ainda sem microfone (ver 2.8).

### 2.8 HTTPS e acesso de fora com o Tailscale

O Tailscale cria uma rede privada entre seus aparelhos: dá HTTPS com certificado válido e acesso fora de casa sem abrir portas no roteador.

```bash
curl -fsSL https://tailscale.com/install.sh | sh && sudo tailscale up
```

Se aparecer `curl: comando não encontrado`, instale-o com `sudo apt install -y curl` e repita. O `tailscale up` mostra um link: abra-o no navegador para autorizar a VM na sua conta do Tailscale.

No painel do Tailscale, em *DNS*, ative **MagicDNS** e **HTTPS Certificates**. Depois:

```bash
sudo tailscale serve --bg 80
```

Se aparecer `Serve is not enabled on your tailnet`, abra o link que o comando mostra, habilite o recurso e espere: o comando continua sozinho e termina com `Success`.

O comando mostra o endereço. O primeiro acesso pode levar alguns segundos enquanto o certificado é emitido. Para conferir a conexão e a publicação:

```bash
sudo tailscale status && sudo tailscale serve status
```

O app passa a abrir em `https://web.<sua-rede>.ts.net` em qualquer aparelho conectado ao Tailscale, inclusive o celular, com o microfone funcionando.

### 2.9 Atualização automática

Para a VM buscar as mudanças do GitHub a cada 15 minutos, abra o agendador do root:

```bash
sudo crontab -e
```

E adicione a linha:

```
*/15 * * * * git -C /var/www/trilha-hsk pull -q
```

### 2.10 Backup

No Proxmox, em *Datacenter → Backup → Add*, agende um backup semanal da VM, de preferência num disco externo. O código já está no GitHub; o backup protege a configuração do servidor.

## Parte 3: depois que estiver no ar

### Firewall

Com o Tailscale, nada precisa ficar exposto além da rede local. Para restringir a VM, ative o firewall do Proxmox (*VM → Firewall*) e libere só as portas 22 (SSH) e 80 (HTTP) a partir da sua rede local. Teste o SSH antes de fechar a sessão atual, como no passo 2.4.

### Outros apps no mesmo servidor

- **Apps leves e pessoais** (sites estáticos, ferramentas pequenas): podem ficar todos nesta VM `web`, cada um numa pasta e servido pelo Caddy. Se usarem tecnologias diferentes (Node, Python…), rode cada um em Docker Compose dentro da mesma VM.
- **Separe numa VM ou LXC própria** o app que:
  - guarda dados importantes num banco de dados (backup e restauração independentes);
  - fica aberto à internet ou a outras pessoas;
  - consome muita CPU ou RAM, ou precisa de outro sistema;
  - é experimental e pode ser apagado sem afetar os outros.
- Regra prática: **uma VM por nível de risco, não uma por app.**

Exemplo de `Caddyfile` com vários apps em caminhos diferentes:

```
:80 {
	encode gzip

	redir /trilha-hsk /trilha-hsk/
	redir /outro-app /outro-app/

	handle_path /trilha-hsk/* {
		root * /var/www/trilha-hsk
		file_server
	}

	handle_path /outro-app/* {
		root * /var/www/outro-app
		file_server
	}

	handle_path /api-exemplo/* {
		reverse_proxy localhost:3000
	}
}
```

As linhas `redir` levam quem digitar o endereço sem a barra final (`/trilha-hsk`) para `/trilha-hsk/`.

### Desativar o GitHub Pages (opcional)

Quando o servidor estiver estável, você pode desligar o Pages em *Settings → Pages*. O repositório continua sendo a fonte do código e a VM continua puxando as atualizações dele. Antes, lembre que o progresso salvo em `belker1.github.io` não passa para o novo endereço.

## Checklist

- [x] App criado no Claude
- [x] Repositório `belker1/trilha-hsk` criado e tornado público
- [x] Código no ramo `main`
- [x] GitHub Pages ativado e conferido
- [ ] Notebook com cabo de rede e sem suspensão ao fechar a tampa
- [x] VM `web` criada com Debian 13
- [ ] IP fixo reservado no roteador para a VM
- [ ] Espaço em disco conferido com `df -h /` (aumentar se for hospedar mais apps)
- [ ] Usuário com sudo e SSH por chave; root e senha bloqueados no SSH
- [x] Caddy servindo o app (`curl -I http://localhost` responde `200 OK`)
- [x] Tailscale instalado e VM autorizada na conta
- [x] `tailscale serve --bg 80` publicando o app em `https://web.<sua-rede>.ts.net`
- [ ] App testado de outro aparelho na rede Tailscale, com o microfone funcionando
- [ ] Atualização automática (cron) configurada
- [ ] Backup semanal agendado no Proxmox
- [ ] Firewall do Proxmox ativado
