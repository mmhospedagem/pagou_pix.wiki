
# 💌 Como adicionar o QR Code PIX e o Copiar e Colar nos e-mails do WHMCS

Esse tutorial mostra como exibir automaticamente o **QRCode do PIX** e o **código copiar e colar** nos e-mails enviados ao cliente — como nos lembretes de fatura, avisos de atraso, etc.

> ⚠️ Requer que o módulo Pagou - PIX esteja corretamente instalado com o hook `EmailTplMergeFields`.

---

## 📧 Templates de e-mail compatíveis

Você pode adicionar o PIX nos seguintes templates (e em outros também, se desejar):

- `Invoice Created`  
- `Invoice Payment Reminder`  
- `First Invoice Overdue Notice`  
- `Second Invoice Overdue Notice`  
- `Third Invoice Overdue Notice`

---

## ✏️ Passo a passo para editar os templates

1. Acesse o **Painel Admin** do WHMCS.

2. Vá até:  
   **Configurações > Modelos de E-mail**  
   Ou no menu:  
   `Setup > Email Templates`

3. Clique no template que deseja editar, por exemplo:  
   **"Invoice Created"**

4. Dentro do corpo do e-mail (campo *Message*), adicione onde desejar as seguintes tags:

### ✅ Exibir o QR Code como imagem:
```html
<p><strong>Pague com PIX:</strong></p>
<p><img src="{$pagou_pix_qrcode}" alt="QRCode do PIX" width="180"></p>
```

### ✅ Exibir o código copiar e colar:
```html
<p><strong>Copiar e colar PIX:</strong></p>
<p>{$pagou_pix_copiarcolar}</p>
```

Você pode colocar os dois juntos, como neste exemplo completo:

```html
<hr>
<p><strong>Pagamento via PIX</strong></p>
<p>Escaneie o QR Code ou copie o código abaixo para pagar sua fatura:</p>
<p><img src="{$pagou_pix_qrcode}" width="180"></p>
<p><strong>Copiar e colar:</strong><br>{$pagou_pix_copiarcolar}</p>
<hr>
```

5. Clique em **Salvar alterações**.

---

## 🧪 Testar envio

- Gere uma nova fatura e envie manualmente um dos e-mails modificados (como "Invoice Created").
- Verifique se o cliente recebeu corretamente o QR Code e o código para copiar e colar.

---

## 🧑‍💻 Como funciona

As variáveis `{$pagou_pix_qrcode}` e `{$pagou_pix_copiarcolar}` foram registradas por meio deste código PHP:

```php
add_hook("EmailTplMergeFields", 1, function ($vars) {
    $merge_fields = [];
    $merge_fields["pagou_pix_copiarcolar"] = "Exibe o texto copiar e colar do PIX no template de e-mail";
    $merge_fields["pagou_pix_qrcode"] = "Adiciona uma imagem do QRCode do PIX no template de e-mail";
    return $merge_fields;
});
```

> Certifique-se de que esse hook esteja presente no caminho:
```
/includes/hooks/pagou_pix.php
```

---
