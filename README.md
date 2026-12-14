# Hesabatlar – Claude üçün

[Azərbaycanca](#azərbaycanca) · [English](#english)

## Azərbaycanca

Hesabatlar-ı Claude-a qoşun və şirkətinizin uçotu barədə birbaşa söhbətdə soruşun: qalıqlar, debitor və kreditor borcları, ƏDV yoxlaması, e-taxes məktubları, e-qaimələr.

**Lazımdır:** [hesabatlar.az](https://hesabatlar.az) hesabı və Claude hesabı.

### Quraşdırma (kompüterdə)

Heç nə yükləmək lazım deyil.

1. **[Hesabatlar-ı Claude-a əlavə et](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hesabatlar&connectorUrl=https%3A%2F%2Fhesabatlar.az%2Fmcp%2Fhesabatlar)** linkini açın və Claude hesabınıza daxil olun. Ad və ünvan artıq yazılmış olmalıdır.
2. Əlavə etməni təsdiqləyin, sonra **Connect** düyməsini basın.
3. Hesabatlar hesabınıza daxil olun və **İcazə ver** düyməsini basın.
4. Yeni söhbətdə yazın: «Hesabatlar-da şirkətlərimi göstər».

**Link açılmırsa:** Claude-da **Plugins → Add → Add custom connector** seçin və bunları yazın:

- Ad: `Hesabatlar`
- Ünvan: `https://hesabatlar.az/mcp/hesabatlar`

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
| Claude Hesabatlar məlumatını görmür | Konnektorun qoşulduğunu yoxlayın, sonra yeni söhbət açın |
| Konnektor əlavə olunmur | Pulsuz Claude planında yalnız bir fərdi konnektor ola bilər |
| Team və ya Enterprise planında əlavə edə bilmirsiniz | Təşkilatın sahibindən (Owner) əlavə etməsini xahiş edin |
| e-taxes sorğusu alınmır | Hesabatlar-da ASAN İmza ilə e-taxes sessiyasını yeniləyin |

Sual üçün: [info@hesabatlar.az](mailto:info@hesabatlar.az) · [Məxfilik](https://hesabatlar.az/privacy) · [Şərtlər](https://hesabatlar.az/terms)

## English

Connect Hesabatlar to Claude and ask about your company's books in chat: balances, receivables and payables, VAT checks, e-taxes mail and tax invoices.

**You need:** a [hesabatlar.az](https://hesabatlar.az) account and a Claude account.

### Set up (on a computer)

There is nothing to download.

1. Open **[Add Hesabatlar to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hesabatlar&connectorUrl=https%3A%2F%2Fhesabatlar.az%2Fmcp%2Fhesabatlar)** and sign in to your Claude account. The name and address should already be filled in.
2. Confirm, then click **Connect**.
3. Log in to Hesabatlar and click **İcazə ver** (Allow).
4. In a new chat, ask: "Show my companies in Hesabatlar."

**If the link does not open the form:** in Claude, choose **Plugins → Add → Add custom connector** and enter:

- Name: `Hesabatlar`
- Address: `https://hesabatlar.az/mcp/hesabatlar`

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
| Claude sees no Hesabatlar data | Check that the connector is connected, then start a new chat |
| The connector cannot be added | A free Claude plan allows only one custom connector |
| You cannot add it on a Team or Enterprise plan | Ask your organization's Owner to add it |
| An e-taxes request fails | Renew the e-taxes session with ASAN İmza in Hesabatlar |

### Claude Code plugin (technical users)

This repository is also a Claude plugin marketplace. The plugin adds the same connection and a short onboarding skill. Installed from the app's Code view or the command line, it stays on that computer and does **not** reach the phone app. Use the connector above for that.

In the app's Code view: **Plugins → Add → Add marketplace → Add from a repository**, paste `elnur-ibr/hesabatlar-claude`, click **Sync**, then **Add to this computer**. Or in a terminal:

```bash
claude plugin marketplace add elnur-ibr/hesabatlar-claude
claude plugin install hesabatlar@hesabatlar
```

Then run `/mcp` in a session and authenticate Hesabatlar.

Questions: [info@hesabatlar.az](mailto:info@hesabatlar.az) · [Privacy](https://hesabatlar.az/privacy/en) · [Terms](https://hesabatlar.az/terms/en)

<sub>Maintainers: bump `version` in `plugins/hesabatlar/.claude-plugin/plugin.json` with every change, or installed copies do not update.</sub>
