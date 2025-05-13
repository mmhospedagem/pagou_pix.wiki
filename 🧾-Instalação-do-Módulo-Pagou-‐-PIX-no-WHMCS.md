## 📥 PASSO 1 — Baixar o módulo

1. Acesse o repositório do GitHub:  
   👉 https://github.com/mmhospedagem/pagou_pix
2. Clique no botão verde **Code** e depois em **Download ZIP**
3. Extraia o ZIP no seu computador (botão direito > **Extrair aqui** ou **Extrair para...**)

## 🌐 PASSO 2 — Enviar os arquivos para o servidor

Você vai precisar usar um programa de FTP como o **FileZilla**.

1. **Abra o FileZilla** e conecte-se ao seu servidor com os dados de FTP (host, usuário e senha)
2. Agora envie os arquivos para os seguintes locais:

| Arquivo ou Pasta                    | Enviar para esta pasta no servidor WHMCS      |
|------------------------------------|-----------------------------------------------|
| `pagou_pix.php` (arquivo solto)    | `/public_html/` ou raiz do WHMCS              |
| `includes/hooks/pagou_pix.php`     | `/public_html/includes/hooks/`                |
| `modules/gateways/pagou_pix/`      | `/public_html/modules/gateways/`              |
| `modules/gateways/pagou_pix.php`   | `/public_html/modules/gateways/`              |

## ⚙️ PASSO 3 — Ativar o módulo no WHMCS

1. Acesse seu WHMCS como **administrador**
2. Vá até: **Configurações > Pagamentos > Gateways de Pagamento**
3. Clique em **Todos os gateways** e localize **Pagou - PIX**
4. Clique em **Ativar**
5. Preencha os dados da sua conta Pagou e clique em **Salvar alterações**

## 🎉 Pronto!

Agora seu WHMCS está pronto para receber pagamentos via **PIX com confirmação automática** usando o **Pagou**!