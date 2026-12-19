<p align="center"><img src="../art/header.png" alt="Logo"></p>

<div align="center">

# Social Login for Forumify

Add social login support to your [forumify](https://forumify.net) instance with a variety of login providers.

![Downloads](https://img.shields.io/packagist/dm/deschutesdesigngroupllc/forumify-social-login-plugin)
![Packagist Version](https://img.shields.io/packagist/v/deschutesdesigngroupllc/forumify-social-login-plugin)
![GitHub License](https://img.shields.io/github/license/deschutesdesigngroupllc/forumify-social-login-plugin)

</div>

## Introduction

Supercharge your forumify instance with our plug-and-play social login plugin. This plugin provides out-of-the-box support for a variety of different login providers that allow members to sign in and register with your community. Instructions for each provider are included in the plugin configuration.

**Currently Supported Login Providers**:

1. PERSCOM
2. Discord
3. Google

We have plans to support as many login providers as possible. You may also reach out to us to suggest a new one for your community.

## Requirements

- PHP 8.2 or higher
- forumify 0.4

## Installation

From the root of your forumify installation, require the plugin with [Composer](https://getcomposer.org):

```bash
composer require deschutesdesigngroupllc/forumify-social-login-plugin
```

Then sign in to the forumify admin panel, open **Plugins**, and activate **Social Login**.

## Configuration

Open the plugin's settings page from the **Plugins** list (or go to `/admin/sociallogin/settings`). Each provider has its own tab, which shows the redirect URL to register with that provider.

| Provider | Redirect URL                                        | Settings                                         |
| -------- | --------------------------------------------------- | ------------------------------------------------ |
| PERSCOM  | `https://your-forum.example/login/callback/perscom` | Enabled, Dashboard URL, Client ID, Client Secret |
| Discord  | `https://your-forum.example/login/callback/discord` | Enabled, Client ID, Client Secret                |
| Google   | `https://your-forum.example/login/callback/google`  | Enabled, Client ID, Client Secret                |

1. Create an OAuth 2 application with the provider and register the redirect URL shown in the settings tab.
   - **PERSCOM**: create an OAuth client in your PERSCOM dashboard. Social login with PERSCOM requires the Enterprise plan. Set **Dashboard URL** to your PERSCOM dashboard address.
   - **Discord**: see the [Discord OAuth 2 documentation](https://discord.com/developers/docs/topics/oauth2).
   - **Google**: see [Setting up OAuth 2.0](https://support.google.com/cloud/answer/6158849?hl=en).
2. Copy the provider's client ID and client secret into the plugin settings.
3. Check **Enabled** and save.

Enabled providers appear as "Continue with" buttons on the forumify login page.

## Support

For support inquiries, please visit [https://www.deschutesdesigngroup.com](https://www.deschutesdesigngroup.com) or email [support@deschutesdesigngroup.com](mailto:support@deschutesdesigngroup.com).

## License

The Social Login plugin for forumify is open-source software licensed under the [MIT License](../LICENSE.md).
