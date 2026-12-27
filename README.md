# Finans Meydanı MCP bağlayıcısı

[English below](#finans-meydanı-mcp-connector)

Finans Meydanı bağlayıcısını ChatGPT ya da Claude'a https://api.finansmeydani.com/mcp adresiyle eklediğinizde asistan
Türkiye'nin resmî ekonomi rakamlarını kaynağı ve açıklanma tarihiyle verir, Finans Meydanı'nın hesaplayıcılarını
çalıştırır ve veri takvimini okur. Bağlayıcı ücretsizdir ve hesap açmadan çalışır. Kurulacak bir şey yoktur.

## Bağlayıcı ne yapar?

- **Rakamlar:** TÜİK, TCMB, Hazine ve diğer kamu kurumlarının açıkladığı rakamları değeri, dönemi, açıklanma tarihi ve
  kaynak kurumuyla verir: enflasyon, politika faizi, TCMB kurları, işsizlik, cari denge, konut fiyatları, asgari ücret
  ve yüzlercesi.
- **Hesaplayıcılar:** brütten nete ve netten brüte maaş, kıdem ve ihbar tazminatı, kredi, kira artışı, motorlu taşıtlar
  vergisi, memur ve emekli zammı gibi hesapları yürürlükteki oran ve tutarlarla yapar; sonuç sitedeki hesaplayıcınınkiyle
  aynıdır.
- **Takvim:** sıradaki veri açıklamalarını ve vergi ödeme günlerini verir.
- **Birleştirme:** iki ya da daha çok seriyi birleştirir (fark, oran, yıllık değişim, ilk dönem = 100, bugünkü fiyatlar,
  dolar karşılığı) ve grafiğini sohbette gösterir.

Her yanıt, rakamın Finans Meydanı'ndaki sayfasının adresini taşır; rakamı o sayfada ve kaynağında denetleyebilirsiniz.
Anlık piyasa fiyatı akışı ve yatırım tavsiyesi bağlayıcının kapsamında yoktur.

## Nasıl eklenir?

- **Claude:** Özelleştir (Customize) → Bağlayıcılar (Connectors). Dizinde Finans Meydanı'nı ekleyin ya da "Özel bağlayıcı
  ekle" ile https://api.finansmeydani.com/mcp adresini girin; istemci kimliği ya da anahtar girmeyin.
- **ChatGPT:** uygulama dizininde (Plugins) Finans Meydanı'nı arayıp yükleyin.

Adım adım anlatım: [finansmeydani.com/asistan-baglayicisi](https://finansmeydani.com/asistan-baglayicisi)

---

# Finans Meydanı MCP connector

Finans Meydanı ([finansmeydani.com](https://finansmeydani.com)) answers questions about Türkiye's official
economic figures with the number, its period, its release date and its source, and runs Turkish pay, severance,
loan, rent and tax calculations with the rates and amounts in force.

This repository documents the hosted MCP server. There is nothing to install: the server runs at

```
https://api.finansmeydani.com/mcp
```

(Streamable HTTP). It is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.finansmeydani)
as `com.finansmeydani/finansmeydani`.

## Connect

- **Claude:** Customize → Connectors. Add Finans Meydanı from the directory, or choose "Add custom connector" and
  enter the address above, with no client ID or key.
- **ChatGPT:** search for Finans Meydanı in the apps directory. In Business, Enterprise and Edu workspaces it can
  also be added by address ("Add custom MCP server", authentication "OAuth or no authentication").
- **Other MCP clients:** add the address above as a remote (Streamable HTTP) server.

Step-by-step guide in Turkish: [finansmeydani.com/asistan-baglayicisi](https://finansmeydani.com/asistan-baglayicisi)

## Tools

Without an account:

| Tool | What it does |
|---|---|
| `search`, `fetch` | Search figures, calculators and pages; fetch a result with its source and page address |
| `get_figure` | Latest value, period and release date of an indicator |
| `get_turkey_inflation` | Consumer and producer prices, core, food and rent inflation |
| `get_turkey_exchange_rates` | Central bank buying and selling rates for the dollar, euro and pound |
| `get_turkey_interest_rates` | Policy rate, overnight lending rate, average deposit and loan rates |
| `get_turkey_central_bank` | Net reserves, net reserves excluding swaps, gross reserves, swap stocks |
| `get_turkey_housing` | House price index, monthly house sales, new-tenant rent index |
| `get_turkey_official_amounts` | Minimum wage, tax brackets, severance ceiling and other amounts in force |
| `next_releases` | Upcoming statistical releases and tax payment days |
| `combine_series` | Difference, ratio, yearly change, rebasing, today's prices or dollar value of series |
| `calculate_turkey_*` | Net and gross salary, severance and notice pay, inflation-adjusted value, rent increase, civil servant and pension raises, term deposit return, loan instalment, motor vehicle tax, earthquake insurance, legal interest, natural gas bill, tax on a property sale's gain |

With a Finans Meydanı account (OAuth): `usage`, followed figures (`list_follows`, `follow_figure`,
`unfollow_figure`), threshold alerts (`list_alerts`, `set_threshold_alert`, `remove_alert`) and
`list_saved_calculations`.

Every answer carries the address of the figure's page on Finans Meydanı, so it can be checked there and at its
source. Live market price feeds and investment advice are outside the connector's scope.

## Terms

[Terms of use](https://finansmeydani.com/kullanim-kosullari) · [Privacy](https://finansmeydani.com/privacy) ·
Contact: iletisim@finansmeydani.com

Finans Meydanı is published by TrendSoft Ltd, registered in England and Wales (company number 16144241).
