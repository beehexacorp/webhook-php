# Beehexa Webhook PHP library

[![Latest Stable Version](https://img.shields.io/packagist/v/beehexa/webhook-php.svg)](https://packagist.org/packages/beehexa/webhook-php)
[![Total Downloads](https://img.shields.io/packagist/dt/beehexa/webhook-php.svg)](https://packagist.org/packages/beehexa/webhook-php)
[![PHP Version](https://img.shields.io/packagist/php-v/beehexa/webhook-php.svg)](https://packagist.org/packages/beehexa/webhook-php)
[![License](https://img.shields.io/packagist/l/beehexa/webhook-php.svg)](https://github.com/beehexacorp/webhook-php/blob/master/LICENSE)

A small PHP library that pushes a message to a webhook endpoint. Build the message once, then send it through the
channel you need: a generic webhook (`DefaultChannel`) or Slack (`SlackChannel`). It is the library behind
[Beehexa Webhook for Magento 2](https://github.com/beehexacorp/magento2-webhook), and it works on its own.

- **Website:** https://www.beehexa.com/
- **Docs:** https://www.beehexa.com/resources/open-source/webhook-php/

## Requirements

| | Supported |
|---|---|
| PHP | 7.2, 8.0, 8.1 (`ext-json`) |
| Depends on | `guzzlehttp/guzzle` 6 or 7 (installed automatically) |

## Installation

```bash
composer require beehexa/webhook-php
```

## Usage

```php
$messageBuilder = new Beehexa\WebhookPhp\Hook\Data\MessageBuilder();
$messageBuilder->setText('product');
$messageBuilder->setEntityId('123');
$messageBuilder->addField('event_name', 'update');
$messageBuilder->addField('entity_type', 'product');
$messageBuilder->addField('entity_id', '123');
$message = $messageBuilder->build();

// Send it to a Slack channel.
$hookURL = 'https://hooks.slack.com/services/xxxx/xxxx/xxxx';
$hookStrategy = new Beehexa\WebhookPhp\Hook\Strategy\SlackChannel($hookURL);

$hookContext = new \Beehexa\WebhookPhp\HookContext($hookStrategy);
$hookContext->exec($message);
```

To post to your own receiver instead, use `Beehexa\WebhookPhp\Hook\Strategy\DefaultChannel`. Both channels take the endpoint URL and an optional API secret: `new DefaultChannel($endpoint, $apiSecret)`.

## More from Beehexa

| Project | Purpose |
|---|---|
| [beehexacorp/magento2-webhook](https://github.com/beehexacorp/magento2-webhook) | Push Magento 2 events to any webhook endpoint (uses this library) |
| [beehexacorp/magento-base](https://github.com/beehexacorp/magento-base) | Shared foundation for Beehexa's Magento 2 modules |

Part of [Beehexa's open-source work](https://www.beehexa.com/resources/open-source/webhook-php/).

## About Beehexa

[Beehexa](https://www.beehexa.com/) builds HexaSync, an integration platform that keeps
e-commerce stores in sync with ERP, CRM, POS and accounting systems.

**[Company profile](https://www.beehexa.com/resources/slides/company-profile/)** · [Website](https://www.beehexa.com/) · support@beehexa.com

## License

[MIT](LICENSE)
