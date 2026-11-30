# O3-Shop

**O3-Shop is an open-source e-commerce platform for PHP**, the community continuation of OXID eShop Community Edition 6.4. GPL-3.0, no vendor lock-in, and an existing OXID eShop 6.x shop can [migrate to it](https://docs.o3-shop.com/en/latest/User/Installation/Migration.html).

[Website](https://www.o3-shop.com) · [Documentation](https://docs.o3-shop.com) · [Community](https://community.o3-shop.com) · [Issues](https://github.com/o3-shop/o3-shop/issues)

## Try it in one command

```bash
docker run -p 8080:80 ghcr.io/o3-shop/o3-shop-demo:latest
```

Shop on http://localhost:8080, admin on http://localhost:8080/admin/. Details: [demo image](https://docs.o3-shop.com/en/latest/User/Installation/DemoImage.html).

## Where to start

| You want to … | Go to |
|---|---|
| Install a shop | [o3-shop](https://github.com/o3-shop/o3-shop): the project package (`composer create-project o3-shop/o3-shop`) |
| Work on the core | [shop-ce](https://github.com/o3-shop/shop-ce): `./docker.sh start` gives you a full dev stack |
| Report a bug or request a feature | [o3-shop/o3-shop issues](https://github.com/o3-shop/o3-shop/issues): **all** issues live there, for every repository |
| Contribute | [How to contribute](https://docs.o3-shop.com/en/latest/Developer/HowToContribute.html) and the [`good first issue`](https://github.com/o3-shop/o3-shop/issues?q=is%3Aopen+label%3A%22good+first+issue%22) label |
| Migrate from OXID eShop 6.x | [Migration guide](https://docs.o3-shop.com/en/latest/User/Installation/Migration.html) |

## Repository map

- **Core:** [shop-ce](https://github.com/o3-shop/shop-ce) (application), [o3-shop](https://github.com/o3-shop/o3-shop) (project package, demo image, central issues)
- **Themes:** [o3-Theme](https://github.com/o3-shop/o3-Theme) (default), [wave-theme](https://github.com/o3-shop/wave-theme), [o3-child](https://github.com/o3-shop/o3-child) (child theme example)
- **Bundled modules:** [paypal-module](https://github.com/o3-shop/paypal-module) (PayPal Checkout), [gdpr-optin-module](https://github.com/o3-shop/gdpr-optin-module), [usercentrics](https://github.com/o3-shop/usercentrics), [tinymce-editor](https://github.com/o3-shop/tinymce-editor), [captcha modules](https://github.com/o3-shop?q=captcha)
- **Shop components:** `shop-composer-plugin`, `shop-facts`, `shop-unified-namespace-generator`, `shop-doctrine-migration-wrapper`, `shop-db-views-generator`, `shop-demodata-*`, `smarty`
- **Developer tooling:** `testing-library`, `shop-ide-helper`, `developer-tools`, `codeception-*`
- **Docs:** [o3-documentation](https://github.com/o3-shop/o3-documentation), the source of [docs.o3-shop.com](https://docs.o3-shop.com)

Archived repositories are kept for reference only.
