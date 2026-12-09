# mysaa-config-server-value

Property files for the MySAA V2 services, served by `mysaa-config-service-v2` (branch `main`).

## File names
- `application-<profile>.yml` (qa, uat, prod): values SHARED by every MySAA V2 service in that environment
  (database, Eureka, internal service URLs, notification icon, Razorpay refunds URL).
- `<spring.application.name>-<profile>.yml`: only the values one service needs for itself (keys, tokens,
  service-specific settings). It overrides the shared file. Gateway and reviews have no own file (nothing of their own).

| Service | Application name |
|---|---|
| mysaa-apigateway-service-v2 | API-GATEWAY-MYSAA-V2 |
| mysaa-auth-service-v2 | API-AUTH-MYSAA-V2 |
| mysaa-banners-service-v2 | API-BANNER-MYSAA-V2 |
| mysaa-cart-service-v2 | API-CART-MYSAA-V2 |
| mysaa-checkout-service-v2 | API-CHECKOUT-MYSAA-V2 |
| mysaa-fcm-service-v2 | API-FCM-MYSAA-V2 |
| mysaa-oms-service-v2 | API-OMS-MYSAA-V2 |
| mysaa-pidge-service-v2 | API-PIDGE-MYSAA-V2 |
| mysaa-product-service-v2 | API-PRODUCT-MYSAA-V2 |
| mysaa-reviews-service-v2 | API-REVIEWS-MYSAA-V2 |
| mysaa-wallet-service-v2 | API-WALLET-MYSAA-V2 |

Dev is not here: dev runs from each service's own `application-dev.yml`.

## Filling in values
Each line still reads its environment variable (`"${DB_URL}"`), so nothing changes until you replace it.
- Plain values (DB URL, user name, Eureka URL, service URLs): write the value.
- Secrets (passwords, keys, tokens): ONLY as `'{cipher}...'`. Start the config server with `ENCRYPT_KEY` set, then
  `curl -u mysaa-config:<config-server-password> http://<config-host>:8122/encrypt -d '<secret>'`
  and paste the output after `{cipher}`. Never commit a secret in plain text.
- Keep this repository private.

## Changing a value
Edit, commit, push to `main`, restart the service.
Check what a service gets: `http://<config-host>:8122/API-CART-MYSAA-V2/qa` (config-server login).
