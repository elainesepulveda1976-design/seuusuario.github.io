# 📦 Instruções de Publicação - Locaweb

## Arquivos da Landing Page SEPPLAN

Esta pasta contém todos os arquivos necessários para publicar seu site no Locaweb.

---

## 📁 Estrutura de Arquivos

```
sepplan-landing-page/
├── index.html          (Página principal)
├── css/
│   └── style.css      (Estilos)
├── js/
│   └── main.js        (JavaScript)
└── README.md          (Documentação técnica)
```

---

## 🚀 Passo a Passo - Publicação no Locaweb

### **Método 1: Upload via Gerenciador de Arquivos (Mais Fácil)**

1. **Acesse o Painel Locaweb**
   - Entre em: https://painel.locaweb.com.br
   - Faça login com seu usuário e senha

2. **Acesse o Gerenciador de Arquivos**
   - Clique em "Hospedagem de Sites"
   - Selecione seu domínio "sepplan.com.br"
   - Clique em "Gerenciador de Arquivos"

3. **Localize a Pasta Correta**
   - Entre na pasta `public_html` (ou `www`)
   - Esta é a pasta raiz do seu site

4. **Faça Upload dos Arquivos**
   - Clique em "Enviar Arquivos" ou "Upload"
   - Selecione TODOS os arquivos:
     - index.html
     - pasta css/ (com style.css dentro)
     - pasta js/ (com main.js dentro)
   - Aguarde o upload completar

5. **Verifique a Estrutura**
   Sua pasta `public_html` deve ficar assim:
   ```
   public_html/
   ├── index.html
   ├── css/
   │   └── style.css
   └── js/
       └── main.js
   ```

6. **Teste o Site**
   - Acesse: http://www.sepplan.com.br
   - Ou: http://sepplan.com.br
   - Aguarde alguns minutos se necessário (propagação DNS)

---

### **Método 2: Upload via FTP (Para Usuários Avançados)**

1. **Obtenha os Dados FTP**
   - No painel Locaweb, procure "Dados FTP"
   - Anote:
     - Servidor FTP: ftp.sepplan.com.br
     - Usuário: (fornecido pela Locaweb)
     - Senha: (sua senha de FTP)

2. **Baixe um Cliente FTP**
   - FileZilla: https://filezilla-project.org
   - WinSCP: https://winscp.net (Windows)
   - Cyberduck: https://cyberduck.io (Mac)

3. **Conecte via FTP**
   - Abra o FileZilla
   - Host: ftp.sepplan.com.br
   - Usuário: [seu usuário FTP]
   - Senha: [sua senha FTP]
   - Porta: 21
   - Clique em "Conexão Rápida"

4. **Faça Upload dos Arquivos**
   - No painel direito, navegue até `public_html`
   - No painel esquerdo, selecione os arquivos da landing page
   - Arraste para o painel direito (upload)
   - Aguarde a transferência completar

5. **Teste o Site**
   - Acesse: http://www.sepplan.com.br

---

## 🔒 Importante: SSL/HTTPS (Certificado de Segurança)

Após publicar, ative o SSL gratuito no Locaweb:

1. No painel Locaweb, vá em "Certificado SSL"
2. Ative o "SSL Grátis Let's Encrypt"
3. Aguarde até 24h para ativação
4. Seu site ficará: https://www.sepplan.com.br (com cadeado)

---

## ✅ Checklist Pós-Publicação

Após publicar, verifique:

- [ ] Site abre em www.sepplan.com.br
- [ ] Site abre em sepplan.com.br (sem www)
- [ ] Logo aparece corretamente
- [ ] Menu funciona (links internos)
- [ ] Botões "Contato" abrem email
- [ ] Botões "Agendar Diagnóstico" abrem email
- [ ] Site é responsivo (teste no celular)
- [ ] Todas as seções estão visíveis
- [ ] Não há erros 404 (arquivo não encontrado)

---

## 🐛 Problemas Comuns e Soluções

### **Problema 1: Site não abre**
**Solução:**
- Aguarde até 2 horas (propagação DNS)
- Limpe cache do navegador (Ctrl + Shift + Del)
- Teste em navegação anônima (Ctrl + Shift + N)

### **Problema 2: CSS não carrega (site sem formatação)**
**Solução:**
- Verifique se a pasta `css/` foi enviada corretamente
- Verifique se `style.css` está dentro de `css/`
- Nome do arquivo deve ser exatamente: `style.css` (minúsculo)

### **Problema 3: JavaScript não funciona**
**Solução:**
- Verifique se a pasta `js/` foi enviada corretamente
- Verifique se `main.js` está dentro de `js/`
- Abra o console do navegador (F12) e veja se há erros

### **Problema 4: Logo não aparece**
**Solução:**
- Logo está hospedado em URL externa (Genspark)
- Deve funcionar normalmente
- Se não aparecer, verifique sua conexão de internet

### **Problema 5: Email não abre ao clicar nos botões**
**Solução:**
- Verifique se tem cliente de email configurado (Outlook, Gmail, etc.)
- Botões usam: `mailto:elaine.sepulveda@sepplan.com.br`
- Isso abre automaticamente seu programa de email

---

## 📞 Suporte Locaweb

Se tiver problemas técnicos com a hospedagem:

- **Telefone:** 0800 979 9000
- **Chat:** Disponível no painel Locaweb
- **Email:** suporte@locaweb.com.br
- **Central de Ajuda:** https://ajuda.locaweb.com.br

---

## 🎯 Próximos Passos Recomendados

Após publicar com sucesso:

1. **Ativar SSL/HTTPS** (segurança)
2. **Configurar Google Analytics** (acompanhar visitantes)
3. **Adicionar Google Search Console** (SEO)
4. **Testar em múltiplos dispositivos** (desktop, tablet, celular)
5. **Compartilhar nas redes sociais**
6. **Adicionar formulário de contato** (opcional - futuro)

---

## 📧 Email do Site

Os botões atualmente abrem o email: **elaine.sepulveda@sepplan.com.br**

Se quiser criar um email profissional (ex: contato@sepplan.com.br):
1. No painel Locaweb, vá em "E-mails"
2. Crie uma nova conta de email
3. Configure no seu dispositivo

---

## ✨ Seu Site Está Pronto!

Depois de seguir estes passos, sua landing page estará:

✅ **Online** em www.sepplan.com.br  
✅ **Profissional** com design moderno  
✅ **Responsiva** (funciona em celular)  
✅ **Otimizada** para SEO  
✅ **Pronta** para gerar leads  

**Parabéns! 🎉**

---

**Desenvolvido para:** SEPPLAN Consultoria Empresarial  
**Data:** Dezembro 2024  
**Contato:** elaine.sepulveda@sepplan.com.br
