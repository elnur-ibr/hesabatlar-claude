# Hesabatlar – Claude üçün

[Azərbaycanca](#azərbaycanca) · [English](#english)

## Azərbaycanca

Hesabatlar-ı Claude-a qoşun və şirkətinizin uçotu barədə birbaşa söhbətdə soruşun: qalıqlar, debitor və kreditor borcları, ƏDV yoxlaması, e-taxes məktubları, e-qaimələr.

**Lazımdır:** [hesabatlar.az](https://hesabatlar.az) hesabı və Claude hesabı.

### Quraşdırma (kompüterdə)

Heç nə yükləmək və ya klonlamaq lazım deyil.

1. Claude Desktop-da və ya [claude.ai](https://claude.ai) saytında **Customize → Plugins → Add → Add marketplace** açın.
2. `elnur-ibr/hesabatlar-claude` yazın və **Hesabatlar** plaginini əlavə edin.
3. Plaginin səhifəsində **Connectors** bölməsində Hesabatlar üçün **Connect** düyməsini basın.
4. Hesabatlar hesabınıza daxil olun və icazə verin.
5. Yeni söhbətdə yazın: «Hesabatlar-da şirkətlərimi göstər».

**Daha qısa yol:** [Hesabatlar-ı konnektor kimi əlavə et](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hesabatlar&connectorUrl=https%3A%2F%2Fhesabatlar.az%2Fmcp%2Fhesabatlar). Bu yol yalnız bağlantını qurur, plaginin köməkçi təlimatı daxil deyil. İki yoldan birini seçin.

### Telefonda

Əvvəlcə yuxarıdakı addımları kompüterdə tamamlayın. Sonra telefonda Claude tətbiqinə **eyni Claude hesabı** ilə daxil olun. Hesabatlar görünmürsə, tətbiqdən çıxıb yenidən daxil olun.

### Nə soruşmaq olar

- «Bank hesablarımızda nə qədər pul var?»
- «Bizə kim borcludur?»
- «Keçən ay üçün ƏDV bəyannaməsini yoxla»
- «Vergidən yeni məktub var?»
- «Bu ay bu məhsulun anbar hərəkətini göstər»

### Təhlükəsizlik

- Claude yalnız sizin Hesabatlar icazələrinizin açdığı şirkətləri və məlumatları görür.
- Parolunuzu və ya ASAN İmza kodunuzu söhbətə yazmayın. Giriş yalnız hesabatlar.az səhifəsində olur.
- e-qaimə imzalamaq və vergi orqanına cavab göndərmək kimi əməliyyatları təsdiqləməzdən əvvəl diqqətlə yoxlayın.
- Girişi istənilən vaxt ləğv edin: Hesabatlar-da **Parametrlər → Qoşulmuş tətbiqlər → Ayır**.

### Problem olarsa

| Problem | Həll |
|---|---|
| Plagin var, amma Claude məlumatı görmür | Konnektorun qoşulduğunu yoxlayın, sonra yeni söhbət açın |
| Konnektor əlavə olunmur | Pulsuz Claude planında yalnız bir fərdi konnektor ola bilər |
| Team və ya Enterprise planında əlavə edə bilmirsiniz | Təşkilatın sahibindən (Owner) əlavə etməsini xahiş edin |
| e-taxes sorğusu alınmır | Hesabatlar-da ASAN İmza ilə e-taxes sessiyasını yeniləyin |

Sual üçün: [info@hesabatlar.az](mailto:info@hesabatlar.az) · [Məxfilik](https://hesabatlar.az/privacy) · [Şərtlər](https://hesabatlar.az/terms)

## English

Connect Hesabatlar to Claude and ask about your company's books in chat: balances, receivables and payables, VAT checks, e-taxes mail and tax invoices.

**You need:** a [hesabatlar.az](https://hesabatlar.az) account and a Claude account.

### Set up (on a computer)

There is nothing to download or clone.

1. In Claude Desktop or on [claude.ai](https://claude.ai), open **Customize → Plugins → Add → Add marketplace**.
2. Enter `elnur-ibr/hesabatlar-claude`, then add the **Hesabatlar** plugin.
3. On the plugin's page, under **Connectors**, click **Connect** for Hesabatlar.
4. Log in to Hesabatlar and allow access.
5. In a new chat, ask: "Show my companies in Hesabatlar."

**Shorter route:** [add Hesabatlar as a connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hesabatlar&connectorUrl=https%3A%2F%2Fhesabatlar.az%2Fmcp%2Fhesabatlar). This sets up the connection only, without the plugin's onboarding skill. Use one route, not both.

### On your phone

Finish the steps above on a computer first. Then sign in to the Claude phone app with the **same Claude account**. If Hesabatlar is missing, sign out of the app and back in.

### What to ask

- "How much is in our bank accounts?"
- "Who owes us money?"
- "Run the VAT declaration checklist for last month"
- "Any new mail from the tax office?"
- "Show this product's stock history for this month"

### Security

- Claude sees only the companies and data your Hesabatlar permissions allow.
- Never type your password or ASAN İmza code in the chat. Login happens only on the hesabatlar.az page.
- Check actions such as signing a tax invoice or replying to the tax office carefully before you confirm them.
- Remove access at any time in Hesabatlar: **Parametrlər → Qoşulmuş tətbiqlər → Ayır**.

### Troubleshooting

| Problem | Fix |
|---|---|
| The plugin is there but Claude sees no data | Check that the connector is connected, then start a new chat |
| The connector cannot be added | A free Claude plan allows only one custom connector |
| You cannot add it on a Team or Enterprise plan | Ask your organization's Owner to add it |
| An e-taxes request fails | Renew the e-taxes session with ASAN İmza in Hesabatlar |

### Claude Code

```bash
claude plugin marketplace add elnur-ibr/hesabatlar-claude
claude plugin install hesabatlar@hesabatlar
```

Then run `/mcp` in a session and authenticate Hesabatlar.

Questions: [info@hesabatlar.az](mailto:info@hesabatlar.az) · [Privacy](https://hesabatlar.az/privacy/en) · [Terms](https://hesabatlar.az/terms/en)

<sub>Maintainers: bump `version` in `plugins/hesabatlar/.claude-plugin/plugin.json` with every change, or installed copies do not update.</sub>
