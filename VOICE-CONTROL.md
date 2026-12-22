# Voice control with Google Home / Nest

"Hey Google, turn on the projector", from any Nest speaker or display in the house. This uses the free, manual way to link Home Assistant to Google. The same link also works for my [Velux blinds](https://github.com/StevieV74/velux-blinds-esphome).

Do you want it easier? The paid [Home Assistant Cloud](https://www.nabucasa.com/) does the same with a few clicks. Skip the steps below in that case, and only expose the entity.

## What you need

- Home Assistant must be reachable from the internet over **HTTPS**, with a host name and a valid certificate. I use DuckDNS.
- A Google account, the same one as in the Google Home app.

> [!WARNING]
> Your Home Assistant login page is then open to the whole internet. Use a strong password and two-factor authentication, and keep Home Assistant up to date.

## Steps

The names of the buttons change now and then. The [official documentation](https://www.home-assistant.io/integrations/google_assistant/) is always leading.

1. **Project.** Create a project in the [Google Home Developer Console](https://console.home.google.com/) and note the project ID.
2. **Integration.** Add a cloud-to-cloud integration to it, choose the device types, and upload an icon of 144 x 144 pixels.
3. **Account linking.** Fill in the values below. Replace `YOUR-DOMAIN` and `YOUR-PROJECT-ID`.

   | Field | Value |
   | --- | --- |
   | OAuth client ID | `https://oauth-redirect.googleusercontent.com/r/YOUR-PROJECT-ID` |
   | Client secret | Any text without special characters |
   | Authorization URL | `https://YOUR-DOMAIN/auth/authorize` |
   | Token URL | `https://YOUR-DOMAIN/auth/token` |
   | Cloud fulfillment URL | `https://YOUR-DOMAIN/api/google_assistant` |
   | Scopes | `email` and `name` |

   Does your address contain a port? Then add it after the domain. Save. The project stays a draft, and that is fine.
4. **Key.** In the Google Cloud console of the same project, create a service account with the role *Service Account Token Creator*. Add a JSON key, rename the file to `SERVICE_ACCOUNT.json` and put it next to `configuration.yaml`. Treat it as a password.
5. **HomeGraph API.** Search for it in the same console and enable it.
6. **Home Assistant.** Add [`google_assistant.example.yaml`](google_assistant.example.yaml) to `configuration.yaml`, fill in the project ID, check the configuration and restart.
7. **Google Home app.** Add a device, choose *Works with Google Home*, and pick your project. Its name starts with `[test]`. Log in to Home Assistant.
8. Say "Hey Google, sync my devices".

## What you can say

| English | Dutch |
| --- | --- |
| Turn on the projector | Zet de projector aan |
| Turn off the projector | Zet de projector uit |
| Turn on the beamer | Zet de beamer aan |

Google only switches `input_boolean.projector`. The automation does the rest, so by voice the projector also cools down before the lift goes up.

## Good to know

- Only expose what you want to control. That is why the example has `expose_by_default: false`.
- Do **not** expose the lift itself (`cover.projector_lift`). Somebody could then raise it while the projector is still hot.
- The lift also moves when nobody is looking. Keep the space under it free.
- Changed a name or added a device? Restart and say "sync my devices" again.
- The project stays in test mode. According to the documentation, syncing by voice can stop after about 30 days, while control keeps working.
