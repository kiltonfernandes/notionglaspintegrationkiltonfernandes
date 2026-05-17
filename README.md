# Notion Glasp Integration

Exporta highlights do Glasp automaticamente usando GitHub Actions.

Destino principal configurado: Notion.

Tambem estao incluidos workflows opcionais para Slack, Google Sheets e Airtable. Eles so rodam quando os secrets correspondentes existem no GitHub.

## Como rodar

1. Adicione os secrets em `Settings > Secrets and variables > Actions`.
2. Abra a aba `Actions` no GitHub.
3. Rode manualmente `Glasp to Notion` para testar.
4. Depois disso, o workflow roda sozinho todos os dias as `09:00 UTC`.

## Secrets necessarios para Notion

| Nome | Valor |
| --- | --- |
| `GLASP_ACCESS_TOKEN` | Token do Glasp em `https://glasp.co/settings/access_token` |
| `NOTION_API_KEY` | Token da integracao interna do Notion |
| `NOTION_DATABASE_ID` | ID do database do Notion que recebe os highlights |

Database criado e testado:

```text
363195bb-0be8-816e-a7e3-fe17cafcf7f5
```

## Estrutura esperada no Notion

O database precisa ter estas propriedades:

| Propriedade | Tipo |
| --- | --- |
| `Name` | Title |
| `URL` | URL |
| `Glasp URL` | URL |
| `Tags` | Multi-select |
| `Highlighted At` | Date |
| `Highlights Count` | Number |

## Guia detalhado

Veja [docs/glasp-export-setup.md](docs/glasp-export-setup.md).
