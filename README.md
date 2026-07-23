# ipam

## Objetivo

Reserva um IP no IPAM, padronizando as informações e garantindo o funcionamento das outras automações que dependem disso.

Para excluir uma reserva usada por um servidor, existe um projeto separado. Para excluir reservas de IP de endereço VIP, este projeto também tem uma role própria para isso.

## Ferramentas

- Ansible Automation Platform: `http://aap.example.com.br/#/login`
- IPAM: `http://ipam.example.local/?page=login`

## Como funciona

O playbook (`ipam.yml`) roda a partir de um host de controle e, dependendo de `delete`:

- `delete == "SIM"`: exclui a reserva de IP (`delete`).
- `delete == "NAO"`: reserva o primeiro IP disponível na vlan escolhida (`ipam`), e envia um e-mail para a equipe de telecom documentando a reserva (`email`).

## Requisitos

- Acesso à API do IPAM.
- Um arquivo `group_vars/all` local, criptografado com `ansible-vault`, com as variáveis reais.

## Uso

```bash
ansible-playbook ipam.yml \
  --vault-password-file .vault_pass \
  -e delete=NAO \
  -e vlan=10.0.0.0/24 \
  -e hostname=novo-servidor
```

## Variáveis

- `delete`: `SIM` ou `NAO`. Obrigatório.
- `vlan`: sub-rede onde reservar o IP (role `ipam`).
- `hostname`: nome do host associado ao IP.
- `tower_user_name`: usuário que está fazendo a reserva, usado no e-mail de aviso.
- `api` e `token`: credencial de acesso à API do IPAM (vault, `group_vars/all`).

## Segurança

Nenhuma credencial fica em texto puro neste repositório. `api` e `token` ficam em `group_vars/all`, criptografado com `ansible-vault`.
