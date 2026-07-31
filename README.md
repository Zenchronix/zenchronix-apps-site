# Zenchronix Apps Site

Central, public privacy-policy and support site for Zenchronix applications.

Live site: https://zenchronix.github.io/zenchronix-apps-site/

## URL structure

Each app uses a stable slug and separate language paths:

- apps/appatlas/en/privacy/
- apps/appatlas/en/support/
- apps/appatlas/zh-cn/privacy/
- apps/appatlas/zh-cn/support/
- apps/mneme/en/privacy/
- apps/mneme/en/support/
- apps/mneme/zh-cn/privacy/
- apps/mneme/zh-cn/support/

The root page and each app entry page choose English or Simplified Chinese from the browser language. Every localized policy and support page remains directly addressable and includes a manual language switch.

## Adding another app

1. Add the app to both central language directories.
2. Create apps/APP-SLUG/index.html as a language router.
3. Add English privacy and support pages under apps/APP-SLUG/en/.
4. Add Simplified Chinese privacy and support pages under apps/APP-SLUG/zh-cn/.
5. Add the app name to the support issue form.
6. Check language purity, internal links, responsive layout, and the published GitHub Pages routes.

Privacy text must describe the shipped app accurately. Update it whenever the app's data collection, local storage, permissions, network use, third-party services, or deletion behavior changes.
