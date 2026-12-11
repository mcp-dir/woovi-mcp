---
name: woovi-mcp
description: Skill da REST API do Woovi na MCP.AI: 184 endpoints em /api/woovi. Sua conta Woovi pelo agente: cobranças Pix, clientes, assinaturas com Pix Automático, pagamentos Pix com aprovação em dois passos, saques, estornos, subcontas, chaves Pix, webhooks, notas fiscais, extrato, TED, empréstimos e stablecoins (USDT, USDC e BRLA: comprar com Pix, vender para Pix e converter). Você conecta com o AppID da sua conta Woovi, e o que cada tool pode fazer segue as permissões desse AppID. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Woovi — REST API skill

Você tem acesso à **Woovi** REST API na MCP.AI.

> Sua conta Woovi pelo agente: cobranças Pix, clientes, assinaturas com Pix Automático, pagamentos Pix com aprovação em dois passos, saques, estornos, subcontas, chaves Pix, webhooks, notas fiscais, extrato, TED, empréstimos e stablecoins (USDT, USDC e BRLA: comprar com Pix, vender para Pix e converter). Você conecta com o AppID da sua conta Woovi, e o que cada tool pode fazer segue as permissões desse AppID.

## Base URL

```
https://api.mcp.ai/api/woovi
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/woovi/account/close \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"accountId":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/woovi/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (184)

#### `woovi_account_close`

ENCERRA a conta. Só com pedido explícito do usuário. Close an Account. Closes an Account. _(POST /api/woovi/account/close)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `accountId` | string | Sim | ID of the Account |

#### `woovi_account_data_check`

MOVE DINHEIRO. Envia um Pix de R$ 0,01 à chave ou conta para conferir o titular; a tarifa do Pix Check é cobrada mesmo se o destino recusar. Check a Pix key or a bank account with a R$ 0,01 Pix. Check _(POST /api/woovi/account/data/check)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Your identifier of the check, unique per company |
| `pixKey` | string | Não | Pix key to check. When sent, holder, account and psp are ignored |
| `pixKeyType` | string | Não | Type of the Pix key. Send it for CPF and PHONE keys, since 11 digits can be both a valid CPF and a mobile number. Send CPF as 11 digits and PHONE in E.164 (`+55...`) (CPF, CNPJ, EMAIL, PHONE, RANDOM) |
| `holder` | object | Não |  |
| `account` | object | Não |  |
| `psp` | object | Não |  |

#### `woovi_account_duplicate`

Duplicates the Account. Duplicates the account associated with the authorization appId. Requires the bank account feature to be enabled. Escopo exigido na credencial: ACCOUNT_POST. _(POST /api/woovi/account/duplicate)_

#### `woovi_account_get`

Get an Account Escopo exigido na credencial: ACCOUNT_GET. _(POST /api/woovi/account/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `accountId` | string | Sim | ID of the Account |

#### `woovi_account_limit_request_create`

Ask to raise the limits of an account. _(POST /api/woovi/account/limit/request/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `companyBankAccountId` | string | Sim | The account whose limits should be raised |
| `documents` | object[] | Sim | The files that justify the increase, between 1 and 10. Upload each one first with POST /api/v1/files using purpose=ACCOUNT_LIMIT_REQUEST. |
| `description` | string | Não | Free text for the analyst reviewing the request |
| `limitRequestReason` | string | Não |  |
| `pixDayLimit` | number | Sim |  |
| `pixNightLimit` | number | Sim |  |
| `pixOutSameHolderDayLimit` | number | Não |  |
| `pixOutSameHolderNightLimit` | number | Não |  |
| `pixOutDifferentHolderDayLimit` | number | Não |  |
| `pixOutDifferentHolderNightLimit` | number | Não |  |
| `pixInSameHolderDayLimit` | number | Não |  |
| `pixInSameHolderNightLimit` | number | Não |  |
| `pixInDifferentHolderDayLimit` | number | Não |  |
| `pixInDifferentHolderNightLimit` | number | Não |  |

#### `woovi_account_limit_request_get`

Get one limit request. Returns one limit-increase request. **This is the endpoint to poll** after _(POST /api/woovi/account/limit/request/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `limitRequestId` | string | Sim | Woovi identifier of the limit request |

#### `woovi_account_limit_request_list`

List your limit requests. Returns the limit-increase requests of your company, newest first. Escopo exigido na credencial: ACCOUNT_LIMITS_GET. _(POST /api/woovi/account/limit/request/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `limit` | integer | Não | How many requests to return (max 100, default 20) |
| `skip` | integer | Não | How many requests to skip |

#### `woovi_account_limits_get`

Get account limits. Retrieves the most recent account limits configured for a given bank account, _(POST /api/woovi/account/limits/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `accountId` | string | Sim | Bank account identifier (ObjectId) for which limits should be returned |

#### `woovi_account_list`

Get a list of Accounts Escopo exigido na credencial: ACCOUNT_GET_LIST. _(POST /api/woovi/account/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `email` | string | Não | You can use the email to filter accounts |
| `skip` | number | Não | Number of items to skip for pagination |
| `limit` | number | Não | Maximum number of items to return |

#### `woovi_account_register_delete`

Delete an account registration. _(POST /api/woovi/account/register/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | CorrelationID of the account register to delete |

#### `woovi_account_register_get`

Get account register by CorrelationID. _(POST /api/woovi/account/register/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | CorrelationID of the account register |

#### `woovi_account_withdraw`

MOVE DINHEIRO. Saca o valor da conta para a conta bancária cadastrada. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_sta _(POST /api/woovi/account/withdraw)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `accountId` | string | Sim | ID of the Account |
| `value` | number | Sim | Value in cents |

#### `woovi_anticipation_approve`

MOVE DINHEIRO. Aprova o pedido de antecipação e dispara o Pix ao beneficiário. Depois de executada, a operação não se desfaz. Approve an anticipation request. Approves a PENDING request and triggers t _(POST /api/woovi/anticipation/approve)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Anticipation request id. |

#### `woovi_anticipation_balance_sync`

Bulk-sync beneficiary balances. _(POST /api/woovi/anticipation/balance/sync)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `items` | object[] | Sim |  |

#### `woovi_anticipation_beneficiary_activate`

Activate a beneficiary. Reactivates a beneficiary previously deactivated. _(POST /api/woovi/anticipation/beneficiary/activate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Sim | Payout key (CPF or CNPJ), with or without mask. |

#### `woovi_anticipation_beneficiary_create`

Register a beneficiary. Registers a beneficiary bound to the company resolved from the app_id. Idempotent on the payout key: send `?return_existing=true` to get the existing beneficiary (200) instead _(POST /api/woovi/anticipation/beneficiary/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `return_existing` | boolean | Não | When `true`, an already-existing beneficiary is returned with 200 instead of a 409. |
| `name` | string | Sim | Beneficiary name. |
| `taxID` | string | Sim | Payout key (CPF or CNPJ), with or without mask. |
| `cpf` | string | Não | The person's CPF. Required when taxID is a CNPJ. |
| `notifyEmail` | string | Não | Email used for notifications. |
| `notifyPhone` | string | Não | Phone used for notifications. |
| `availableAmount` | integer | Não | Available balance, in cents. |
| `maxAdvanceableAmount` | integer | Não | Advanceable limit, in cents. |
| `feeDestinationAccountId` | string | Não | Fee destination account (overrides the company setting). |
| `paymentDaysOverride` | integer[] | Não | Per-beneficiary payment days (1-31). |
| `frequencyOverride` | object | Não | Per-beneficiary rolling frequency window. |
| `correlationID` | string | Não | Your correlation ID, echoed back in the response. |

#### `woovi_anticipation_beneficiary_deactivate`

Deactivate a beneficiary. Deactivates a beneficiary; blocks new anticipations and app login. _(POST /api/woovi/anticipation/beneficiary/deactivate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Sim | Payout key (CPF or CNPJ), with or without mask. |

#### `woovi_anticipation_list`

List anticipation requests. Lists the company's anticipation requests. Poll `?status=PENDING` to discover requests awaiting your approval before settlement. Requires the `anticipation.request.read` sc _(POST /api/woovi/anticipation/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `status` | string | Não | Filter by status. (PENDING, PROCESSING, CONFIRMED, CANCELED, PAID, OVERDUE, FAILED) |
| `limit` | integer | Não | Max items to return (default 100, capped at 1000). |

#### `woovi_anticipation_reject`

Reject an anticipation request. _(POST /api/woovi/anticipation/reject)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Anticipation request id. |
| `reason` | string | Não | Optional rejection reason (audited). |

#### `woovi_application_scopes_list`

List the API scope groups an application can request. _(POST /api/woovi/application/scopes/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `code` | string | Não | Filter by scope group code |

#### `woovi_billing_rule_get`

Get the billing rule. Returns the billing rule of your company: one rule per notification _(POST /api/woovi/billing/rule/get)_

#### `woovi_billing_rule_update`

Change the billing rule. Changes the notifications you send and keeps everything else. Each _(POST /api/woovi/billing/rule/update)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `notifications` | object[] | Sim | One change per notification type at most. |

#### `woovi_boleto_transaction_get`

Get a boleto transaction. Returns one boleto transaction of your company. _(POST /api/woovi/boleto/transaction/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `boletoTransactionID` | string | Sim | The boleto transaction id, as delivered in the webhook. |

#### `woovi_boleto_transaction_list`

List boleto transactions. Lists the boleto transactions of your company, most recent first, so you can _(POST /api/woovi/boleto/transaction/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | string | Não | Only transactions of this type. (BOLETO_IN, BOLETO_OUT) |
| `status` | string | Não | Only transactions in this status. (CREATED, PROCESSING, PENDING, CONFIRMED, REJECTED) |
| `start` | string | Não | Only transactions created from this date on. |
| `end` | string | Não | Only transactions created up to this date. |
| `settledStart` | string | Não | Only transactions settled from this date on. |
| `settledEnd` | string | Não | Only transactions settled up to this date. |
| `skip` | integer | Não | Rows to skip. Capped at 10000 — past that, narrow the window with the date filters instead of paginating deeper.  |
| `limit` | integer | Não | Rows to return. |

#### `woovi_boleto_validate`

Validate a boleto by barcode. Validates a boleto by its barcode before paying it. This is step 1 of the _(POST /api/woovi/boleto/validate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `barcode` | string | Sim | The boleto barcode. Must have 44, 47 or 48 digits. |

#### `woovi_cashback_balance_get`

Get the exclusive cashback amount an user still has to receive by taxID. _(POST /api/woovi/cashback/balance/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Sim | The raw tax ID from the customer you want to get the balance. |

#### `woovi_cashback_create`

MOVE DINHEIRO. Concede cashback a um cliente. Get or create cashback for a customer.. Create a new cashback exclusive for the customer with a given taxID. If the customer already has a pending excluis _(POST /api/woovi/cashback/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Não | Customer taxID (CPF or CNPJ) |
| `value` | number | Não | Cashback value in centavos |

#### `woovi_charge_card_checkout_create`

Create the credit card checkout of a charge. _(POST /api/woovi/charge/card/checkout/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | charge ID or correlation ID. You will need URI encoding if your correlation ID has characters outside the ASCII set or reserved characters (%, \#, /). |

#### `woovi_charge_create`

Create a new Charge. Endpoint to create a new Charge for a customer. _(POST /api/woovi/charge/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `return_existing` | boolean | Não | Make the endpoint idempotent, will return an existent charge if already has a one with the correlationID |
| `correlationID` | string | Sim | Your correlation ID to keep track of this charge |
| `value` | number | Sim | Value in cents of this charge |
| `type` | string | Não | Charge type is used to determine whether a charge will have a deadline, fines and interests, and which payment methods the payer can use.  - `DYNAMIC`: Pix only. This is the default when `type` is not sent. - `PIX_CREDIT`: the payer chooses between Pix and credit card. - `CREDIT_CARD`: credit card only.  `PIX_CREDIT` and `CREDIT_CARD` need credit card enabled on your account and a customer with a valid name and CPF/CNPJ.  (DYNAMIC, OVERDUE, BOLETO, PIX_CREDIT, CREDIT_CARD) |
| `cardInstallments` | integer | Não | Maximum number of credit card installments the payer can choose, from 1x up to this number. Needs a charge that accepts credit card and installments enabled on your account, and cannot exceed your account's maximum number of installments. Defaults to 1. |
| `comment` | string | Não | Comment to be added in infoPagador |
| `expiresIn` | number | Não | Expires the charge in seconds (minimum is 5 minutes) |
| `expiresDate` | string | Não | Expiration date of the charge. Only in ISO 8601 format. |
| `dueDate` | string | Não | Due date for OVERDUE, BOLETO, or subscription charges in ISO 8601 format. |
| `customer` | object | Não | Customer field is not required. However, if you decide to send it, you must send at least one of the following combinations, name + taxID or name + email or name + phone. |
| `ensureSameTaxID` | boolean | Não | true to ensure that the payer taxID must be the same as the customer taxID. |
| `fixedLocation` | boolean | Não | true to fix the qrcode of the charge, same qrcode to all future charges. |
| `paymentLinkID` | string | Não | Payment Link ID, used to link charges to the same qrCode. |
| `daysForDueDate` | number | Não | Time in days until the charge hits the deadline so fines and interests start applying. This property is only considered for charges of type OVERDUE |
| `daysAfterDueDate` | number | Não | Time in days that a charge is still payable after the deadline. This property is only considered for charges of type OVERDUE |
| `interests` | object | Não | Interests configuration. This property is only considered for charges of type OVERDUE |
| `fines` | object | Não | Fines configuration. This property is only considered for charges of type OVERDUE |
| `discountSettings` | object | Não | Discount settings for the charge. This property is only considered for charges of type OVERDUE and BOLETO.  **Boleto.** On a `BOLETO` charge the discount is registered on the boleto at the bank and on its Pix QR code, so the payer gets the same discount on both. Early-payment discount on boleto must be enabled for your account; without it `discountSettings` is ignored on boleto charges. Boleto accepts only `FIXED_VALUE_UNTIL_SPECIFIED_DATE` and `PERCENTAGE_UNTIL_SPECIFIED_DATE`, with up to 3 entries in `discountFixedDate`, and every discount date must fall on or before the boleto due date. Other modalities, more than 3 entries or a date after the due date return `400`.  **How it interacts with `fines` and `interests`.** Discount only applies to payments **before** the due date (controlled by `daysForDueDate`). On or after the due date the discount is gone, and `fines` (applied once) and `interests` (accruing per day) start adding **on top of** `value`. Use the [day-by-day simulator](https://github.com/entria/woovi/blob/main/packages/openpix/scripts/api/charge/simulateChargeDiscount.ts) to preview the totals a payer sees on each day of the charge lifecycle.  **Modality enum** follows the BACEN COBV (Cobrança com Vencimento) spec — see [bacen.github.io/pix-api](https://bacen.github.io/pix-api/) for the upstream reference.  **Shape of the object depends on `modality`:**   - For `FIXED_VALUE_UNTIL_SPECIFIED_DATE` and `PERCENTAGE_UNTIL_SPECIFIED_DATE`, provide `discountFixedDate` (array of items with `daysActive` and `value`). When multiple entries match the current day (i.e. their `daysActive` window has not yet expired), the entry with the **largest** discount wins.   - For the four advance-day modalities (`VALUE_PER_RUNNING_DAY_ADVANCE`, `VALUE_PER_BUSINESS_DAY_ADVANCE`, `PERCENTAGE_PER_RUNNING_DAY_ADVANCE`, `PERCENTAGE_PER_BUSINESS_DAY_ADVANCE`), provide a single `value`.  **Rounding.** Computed discount and interest amounts are rounded to the nearest cent.  |
| `additionalInfo` | object[] | Não | Additional info of the charge |
| `enableCashbackPercentage` | boolean | Não | true to enable cashback and false to disable. |
| `enableCashbackExclusivePercentage` | boolean | Não | true to enable fidelity cashback and false to disable. |
| `subaccount` | string | Não | Pix key of the subaccount to receive the charge |
| `pixKey` | string | Não | Pix key the charge is received on, instead of the account default key. Send the key itself, as returned by `POST /api/v1/pix-keys`.  The key must be active and belong to the same account the charge is created on; otherwise the request is rejected with `400` (`Pix key not found`) and no charge is created. When not sent, the account default key is used.  |
| `splits` | object[] | Não | This is the array that will configure how will be splitted the value of the charge |

#### `woovi_charge_delete`

Delete a charge Escopo exigido na credencial: CHARGE_DELETE. _(POST /api/woovi/charge/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | charge ID or correlation ID. You will need URI encoding if your correlation ID has characters outside the ASCII set or reserved characters (%, \#, /). |

#### `woovi_charge_get`

Get one charge Escopo exigido na credencial: CHARGE_GET. _(POST /api/woovi/charge/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | charge ID or correlation ID. You will need URI encoding if your correlation ID has characters outside the ASCII set or reserved characters (%, \#, /). |

#### `woovi_charge_list`

Get a list of charges Escopo exigido na credencial: CHARGE_GET_LIST. _(POST /api/woovi/charge/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `start` | string | Não | Start date used in the query. Complies with RFC 3339. |
| `end` | string | Não | End date used in the query. Complies with RFC 3339. |
| `status` | string | Não |  (ACTIVE, COMPLETED, EXPIRED) |
| `customer` | string | Não | Customer Correlation ID |
| `subscription` | string | Não | Subscription Correlation ID |

#### `woovi_charge_qrcode_image`

Get an image of Qr Code from a Charge Escopo exigido na credencial: CHARGE_IMAGE_GET. _(POST /api/woovi/charge/qrcode/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | charge link payment ID |
| `size` | string | Não | Size for the image. This size should be between 600 and 4096. if the size parameter was not passed, the default value will be 1024. |

#### `woovi_charge_refund_create`

MOVE DINHEIRO. Devolve ao pagador o valor (total ou parcial) de uma cobrança paga. correlationID é a chave de idempotência. Create a new refund for a charge. Endpoint to create a new refund for a char _(POST /api/woovi/charge/refund/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The correlation ID of the charge. You will need URI encoding if your correlation ID has characters outside the ASCII set or reserved characters (%, \#, /). |
| `correlationID` | string | Sim | Your correlation ID to keep track for this refund |
| `value` | number | Não | Value in cents for this refund |
| `comment` | string | Não | Comment for this refund. Maximum length of 140 characters. |

#### `woovi_charge_refund_list`

Get all refunds of a charge. Endpoint to get all refunds of a charge Escopo exigido na credencial: CHARGE_REFUND_GET_LIST. _(POST /api/woovi/charge/refund/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The correlation ID of the charge. You will need URI encoding if your correlation ID has characters outside the ASCII set or reserved characters (%, \#, /). |

#### `woovi_charge_update_expiration`

Edit expiration date of a charge Escopo exigido na credencial: CHARGE_PATCH. _(POST /api/woovi/charge/update/expiration)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | correlation ID. You will need URI encoding if your correlation ID has characters outside the ASCII set or reserved characters (%, \#, /). |
| `expiresDate` | string | Não | Expiration date of the charge. Only in ISO 8601 format. |

#### `woovi_company_get`

Get a Company Escopo exigido na credencial: COMPANY_GET. _(POST /api/woovi/company/get)_

#### `woovi_customer_create`

Create a new Customer. Endpoint to create a new Customer Escopo exigido na credencial: CUSTOMER_POST. _(POST /api/woovi/customer/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | Sim |  |
| `email` | string | Não |  |
| `phone` | string | Não |  |
| `taxID` | string | Não |  |
| `correlationID` | string | Não |  |
| `address` | object | Não |  |

#### `woovi_customer_get`

Get one customer Escopo exigido na credencial: CUSTOMER_GET. _(POST /api/woovi/customer/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Correlation ID or Tax ID |

#### `woovi_customer_list`

Get a list of customers Escopo exigido na credencial: CUSTOMER_GET_LIST. _(POST /api/woovi/customer/list)_

#### `woovi_customer_update`

Update a Customer. Endpoint to update a Customer Escopo exigido na credencial: CUSTOMER_PATCH. _(POST /api/woovi/customer/update)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | correlation ID |
| `name` | string | Não |  |
| `email` | string | Não |  |
| `phone` | string | Não |  |
| `taxID` | string | Não |  |
| `address` | object | Não |  |

#### `woovi_dispute_evidence_add`

Upload new evidence. Upload evidence files for a dispute (MED). _(POST /api/woovi/dispute/evidence/add)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | id of the dispute the evidence belongs to |
| `documents` | object[] | Não | documents for upload |

#### `woovi_dispute_get`

Get one dispute Escopo exigido na credencial: DISPUTE_GET. _(POST /api/woovi/dispute/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The id must be the endToEndId of the transaction that originated the Dispute |

#### `woovi_dispute_list`

Get a list of disputes Escopo exigido na credencial: DISPUTE_GET_LIST. _(POST /api/woovi/dispute/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `start` | string | Não | Start date used in the query. Complies with RFC 3339. |
| `end` | string | Não | End date used in the query. Complies with RFC 3339. |

#### `woovi_emv_decode`

Parse EMV (PIX) QR code and optionally resolve COB/REC locations Escopo exigido na credencial: DECODE_EMV_POST. _(POST /api/woovi/emv/decode)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `emv` | string | Sim | Raw EMV / PIX QR payload (text) |

#### `woovi_funds_recovery_cancel`

Cancel a funds recovery (MED). _(POST /api/woovi/funds/recovery/cancel)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `dictId` returned when the funds recovery was created |

#### `woovi_funds_recovery_create`

MOVE DINHEIRO. Abre um pedido de devolução (MED) de um Pix enviado. Open a funds recovery (MED). Endpoint to open a funds recovery (MED) for a Pix transaction sent from your account. _(POST /api/woovi/funds/recovery/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `transactionEndToEndId` | string | Sim | The endToEndId of the Pix transaction sent from your account that you want to recover |
| `situationType` | string | Sim | The situation that motivated the funds recovery:   - `SCAM`: scam (e.g. fake sale, fake invoice, social engineering)   - `ACCOUNT_TAKEOVER`: account takeover   - `COERCION`: coercion (e.g. kidnapping, extortion)   - `FRAUDULENT_ACCESS`: fraudulent access to credentials   - `OTHER`: other kind of fraud   - `UNKNOWN`: unknown kind of fraud  (SCAM, ACCOUNT_TAKEOVER, COERCION, FRAUDULENT_ACCESS, OTHER, UNKNOWN) |
| `details` | string | Sim | Detailed description of what happened. The more context, the better for the analysis. |

#### `woovi_funds_recovery_disputes`

List the disputes related to a funds recovery (MED). _(POST /api/woovi/funds/recovery/disputes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `dictId` of the funds recovery (its `rootTransactionId` is also accepted) |

#### `woovi_funds_recovery_get`

Get one funds recovery (MED). Endpoint to get a funds recovery (MED). Use it to follow the progress of the funds recovery through the `status` and `events` fields. Escopo exigido na credencial: FUNDS_ _(POST /api/woovi/funds/recovery/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `dictId` returned when the funds recovery was created |

#### `woovi_funds_recovery_infraction_reports`

List the infraction reports of a funds recovery (MED). _(POST /api/woovi/funds/recovery/infraction/reports)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `dictId` of the funds recovery (its `rootTransactionId` is also accepted) |

#### `woovi_funds_recovery_refund_solicitations`

List the refund solicitations of a funds recovery (MED). _(POST /api/woovi/funds/recovery/refund/solicitations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `dictId` of the funds recovery (its `rootTransactionId` is also accepted) |

#### `woovi_installment_charge`

Cobra uma parcela do cliente pelo Pix Automático. _(POST /api/woovi/installment/charge)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The globalID of the installment. |
| `value` | number | Não | Valor da cobrança (Opcional) |

#### `woovi_installment_charge_retry`

Tenta de novo cobrar uma parcela do cliente pelo Pix Automático. _(POST /api/woovi/installment/charge/retry)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The globalID of the installment. |
| `value` | number | Não | Valor da cobrança (Opcional) |

#### `woovi_installment_get`

Get one installment Escopo exigido na credencial: SUBSCRIPTION_INSTALLMENT_GET. _(POST /api/woovi/installment/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The globalID of the installment or the endToEndId from transaction. |

#### `woovi_installment_list`

Get a list of installments by subscription Escopo exigido na credencial: SUBSCRIPTION_INSTALLMENT_GET_LIST. _(POST /api/woovi/installment/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The globalID of the subscription. |

#### `woovi_invoice_cancel`

Cancel an invoice _(POST /api/woovi/invoice/cancel)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |

#### `woovi_invoice_create`

Create a new invoice _(POST /api/woovi/invoice/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `description` | string | Não |  |
| `billingDate` | string | Não |  |
| `correlationID` | string | Não |  |
| `charge` | string | Não |  |
| `value` | number | Não |  |
| `customerId` | string | Não |  |
| `customer` | object | Não |  |

#### `woovi_invoice_integration_create`

Create or upsert the invoice integration for the authenticated company. _(POST /api/woovi/invoice/integration/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `cityServiceCode` | string | Não |  |
| `municipalSubscription` | string | Não |  |
| `rpsNumber` | string | Não |  |
| `specialTax` | string | Não |  |
| `taxRegime` | string | Não |  |
| `federalTaxDetermination` | string | Não |  |
| `municipalTaxDetermination` | string | Não |  |
| `isPortalNacional` | boolean | Não |  |
| `isActive` | boolean | Não |  |

#### `woovi_invoice_integration_get`

Get the invoice integration status and config for the authenticated company _(POST /api/woovi/invoice/integration/get)_

#### `woovi_invoice_integration_test`

Issue a test invoice for the invoice integration. _(POST /api/woovi/invoice/integration/test)_

#### `woovi_invoice_integration_toggle`

Activate or deactivate the invoice integration for the authenticated company _(POST /api/woovi/invoice/integration/toggle)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `isActive` | boolean | Sim |  |

#### `woovi_invoice_integration_update`

Update the tax fields of the invoice integration. _(POST /api/woovi/invoice/integration/update)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `cityServiceCode` | string | Não |  |
| `municipalSubscription` | string | Não |  |
| `rpsNumber` | string | Não |  |
| `specialTax` | string | Não |  |
| `taxRegime` | string | Não |  |
| `legalNature` | string | Não |  |
| `federalTaxDetermination` | string | Não |  |
| `municipalTaxDetermination` | string | Não |  |
| `isPortalNacional` | boolean | Não |  |

#### `woovi_invoice_list`

Get invoices _(POST /api/woovi/invoice/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `start` | string | Não |  |
| `end` | string | Não |  |
| `skip` | number | Não |  |
| `limit` | number | Não |  |

#### `woovi_invoice_pdf`

Get invoice PDF document _(POST /api/woovi/invoice/pdf)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |

#### `woovi_invoice_xml`

Get invoice XML document _(POST /api/woovi/invoice/xml)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |

#### `woovi_kyc_bc_protection_get`

Read the BC Protege+ gate of an account register. _(POST /api/woovi/kyc/bc/protection/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Identifies the account register: the `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ (digits that form a valid CNPJ are looked up as a tax ID). Always scoped to the authenticated company — a register of another company is not found.  |

#### `woovi_kyc_bc_protection_resend`

Re-run the BC Protege+ verification for one tax ID. _(POST /api/woovi/kyc/bc/protection/resend)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |
| `taxID` | string | Sim | The register's CNPJ, or the CPF of one of its active ADMIN representatives. Any other tax ID is refused.  |

#### `woovi_kyc_documents_add`

Attach company documents to an account register. _(POST /api/woovi/kyc/documents/add)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |
| `documents` | object[] | Sim | The same `fileId` cannot appear twice in the request. |

#### `woovi_kyc_documents_list`

List the company documents of an account register. _(POST /api/woovi/kyc/documents/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Identifies the account register: the `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ (digits that form a valid CNPJ are looked up as a tax ID). Always scoped to the authenticated company — a register of another company is not found.  |

#### `woovi_kyc_email_code_send`

Send the email code to a ceremony admin. _(POST /api/woovi/kyc/email/code/send)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ.  |
| `representativeId` | string | Sim | The representative `id` from `GET /api/v1/kyc/representatives`. |

#### `woovi_kyc_email_code_verify`

Confirm the email code a ceremony admin received. _(POST /api/woovi/kyc/email/code/verify)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ.  |
| `representativeId` | string | Sim | The representative `id` from `GET /api/v1/kyc/representatives`. |
| `code` | string | Sim | The 6 digits the administrator received by email. |

#### `woovi_kyc_onboarding_create`

Create a KYC onboarding. Creates a new KYC onboarding for a merchant. Returns a link that should be sent _(POST /api/woovi/kyc/onboarding/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Sim | TaxID da empresa do merchant. CNPJ no fluxo brasileiro; EIN/CUIT/RUC etc. quando `internationalAccount` e true.  |
| `taxIDType` | string | Não | Tipo do taxID da empresa. Default `BR:CNPJ`. Obrigatorio quando `internationalAccount` e true (ex. `EUA:EIN`, `AR:CUIT`, `PY:RUC`).  |
| `partner` | boolean | Não | Opt-in para criar uma empresa afiliada (partner-style). Quando true, exige `company` (o `user` e opcional) e que a empresa autenticada tenha a feature `PARTNER` (+ `KYC_ONBOARDING_LINK`). Sem `partner: true`, o fluxo permanece BAAS (AccountRegister na empresa autenticada).  |
| `internationalAccount` | boolean | Não | Quando true, cria onboarding internacional (`INTERNACIONAL_ACCOUNT` + feature `KYC_INTERNACIONAL`). Requer que a empresa autenticada tenha a feature `KYC_INTERNACIONAL`.  |
| `correlationID` | string | Não | Identificador unico para idempotencia. Se nao informado, o taxID sera usado. |
| `website` | string | Não | Website da empresa do merchant. Gravado no AccountRegister e, no modo `partner`, tambem na Company afiliada. Num replay idempotente so e preenchido se ainda estiver vazio.  |
| `businessDescription` | string | Não | Descricao da atividade da empresa. Gravado no AccountRegister e, no fluxo brasileiro, e o unico campo que libera a etapa `COMPANY_DATA` do onboarding — enviar aqui poupa essa etapa do wizard. Num replay idempotente so e preenchido se ainda estiver vazio.  |
| `redirectUrl` | string | Não | URL para onde o merchant sera redirecionado apos concluir o onboarding. Quando informado, a pagina final do fluxo KYC redireciona automaticamente apos 5 segundos.  |
| `representatives` | object[] | Não | Socios/representantes da empresa (fluxo brasileiro) |
| `company` | object | Não | When `partner: true`, creates a new affiliate Company under the authenticated partner (partner-style onboarding) and attaches the onboarding link to that company instead of the BAAS company. `company` is required; `user` is optional.  |
| `user` | object | Não | Optional admin user created for the affiliate company. When omitted, the affiliate is created without an admin user.  |

#### `woovi_kyc_onboarding_submit`

Submit an account register for compliance review. _(POST /api/woovi/kyc/onboarding/submit)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ.  |

#### `woovi_kyc_phone_code_send`

Send the WhatsApp phone code to a ceremony admin. _(POST /api/woovi/kyc/phone/code/send)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ.  |
| `representativeId` | string | Sim | The representative `id` from `GET /api/v1/kyc/representatives`. |

#### `woovi_kyc_phone_code_verify`

Confirm the WhatsApp phone code a ceremony admin received. _(POST /api/woovi/kyc/phone/code/verify)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ.  |
| `representativeId` | string | Sim | The representative `id` from `GET /api/v1/kyc/representatives`. |
| `code` | string | Sim | The 6 digits the administrator received on WhatsApp. |

#### `woovi_kyc_pix_authentication_create`

Create a Pix authentication ceremony for a representative. _(POST /api/woovi/kyc/pix/authentication/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Identifies the account register. Accepts the `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ.  |
| `representativeId` | string | Sim | The representative subdoc id. A CPF is not accepted: a CPF can appear twice on the same register when a representative was deactivated and replaced, and the RFI surfaces obscure it.  |

#### `woovi_kyc_pix_authentication_get`

Read the result of a Pix authentication ceremony. _(POST /api/woovi/kyc/pix/authentication/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixAuthenticationId` | string | Sim | The `pixAuthentication.id` returned by the create call. |

#### `woovi_kyc_representative_create`

Add a representative, optionally with its documents. _(POST /api/woovi/kyc/representative/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |
| `name` | string | Sim |  |
| `taxID` | string | Sim | CPF, with or without mask |
| `type` | string | Não | ADMIN owes the Pix authentication and the BC Protege+ release (ADMIN, REPRESENTATIVE) |
| `birthDate` | string | Não |  |
| `email` | string | Não |  |
| `phone` | string | Não |  |
| `motherName` | string | Não |  |
| `address` | object | Não |  |
| `documents` | object[] | Não |  |

#### `woovi_kyc_representative_documents_add`

Attach identity and selfie files to a representative. _(POST /api/woovi/kyc/representative/documents/add)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |
| `representativeId` | string | Sim |  |
| `documents` | object[] | Sim |  |

#### `woovi_kyc_representatives_list`

List the representatives of an account register. _(POST /api/woovi/kyc/representatives/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Identifies the account register: the `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ (digits that form a valid CNPJ are looked up as a tax ID). Always scoped to the authenticated company — a register of another company is not found.  |

#### `woovi_kyc_rfi_answer`

Answer the file items of an open request for information. _(POST /api/woovi/kyc/rfi/answer)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim |  |
| `documents` | object[] | Não | Company files answering the request. |
| `representatives` | object[] | Não |  |

#### `woovi_kyc_rfi_get`

Read the request for information of an account register. _(POST /api/woovi/kyc/rfi/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Identifies the account register: the `correlationID` sent to `POST /api/v1/kyc/onboarding`, or the register's CNPJ (digits that form a valid CNPJ are looked up as a tax ID). Always scoped to the authenticated company — a register of another company is not found.  |

#### `woovi_kyc_validation_create`

Create a KYC validation for a Tax ID. _(POST /api/woovi/kyc/validation/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxId` | string | Sim | CPF (11 digits) or CNPJ (14 digits) to be screened. A mask is accepted — everything that is not a digit is stripped before validation.  |
| `correlationID` | string | Sim | Your own identifier for this validation. It is the idempotency key: sending the same `correlationID` again returns the original validation with `200` and is **not** billed a second time. It is also how you read the result back.  |

#### `woovi_kyc_validation_get`

Get a KYC validation by correlationID. _(POST /api/woovi/kyc/validation/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` you sent when creating the validation. |

#### `woovi_loan_create`

MOVE DINHEIRO. Contrata o empréstimo de uma simulação aprovada (woovi_loan_simulate) e, depois da aprovação da Woovi, envia o Pix do valor ao tomador. Cria uma dívida com parcelas. correlationID é a c _(POST /api/woovi/loan/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `simulationId` | string | Sim | An `APPROVED` simulation of your company, not yet expired. Amount, term and period come from it. |
| `pixKey` | string | Não | Pix key that receives the money: CPF or CNPJ digits, phone in E.164, e-mail or random key (EVP). It must be a key of the borrower; a key of anyone else is refused with `PIX_KEY_NOT_BORROWER`. Leave the field out to pay the borrower's CPF/CNPJ key; `null` is not accepted.  |
| `correlationID` | string | Sim | Your identifier, unique per company. A repeated correlationID returns the same operation and never originates a second loan. |

#### `woovi_loan_get`

Get a loan. State of one loan: outstanding balance, every installment with its late fee and what settles it today, repayments and the disbursement Pix. _(POST /api/woovi/loan/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `operationId` returned at origination. |
| `date` | string | Não | Read the installments as of this day (`YYYY-MM-DD`); `daysLate`, `lateFee` and `amountDue` are priced for it. Omitted, today.  |

#### `woovi_loan_list`

List your loans. Returns the loans your company originated, newest first, 20 per page. Pass `taxID` to narrow it to one borrower. _(POST /api/woovi/loan/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Não | Borrower document (CPF or CNPJ), with or without mask. Omitted, every loan of your company. |
| `status` | string | Não |  (ACTIVE, SETTLED, WRITTEN_OFF, CANCELLED) |
| `date` | string | Não | Read the installments as of this day (`YYYY-MM-DD`); `daysLate`, `lateFee` and `amountDue` are priced for it. Omitted, today.  |
| `skip` | integer | Não |  |
| `limit` | integer | Não |  |

#### `woovi_loan_payoff_charge`

Issue a Pix charge to pay a loan. _(POST /api/woovi/loan/payoff/charge)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `operationId` returned at origination. |
| `scope` | string | Sim | NEXT charges the first unpaid installment, INSTALLMENTS the ones in `seqs`, ALL the whole outstanding balance. (NEXT, INSTALLMENTS, ALL) |
| `seqs` | integer[] | Não | Required for INSTALLMENTS and not accepted otherwise. Must be contiguous and start at the first unpaid installment. |
| `amount` | integer | Não | Optional partial payment, in cents, up to what is still owed on the chosen installments. Omitted, the charge covers all of it. |
| `extras` | object[] | Não | Amounts of your own to collect in the same Pix (a rental, a fee), each sent to its key when the charge is paid. Keys must not repeat. They are added on top of the installment.  |
| `customer` | object | Não | Who the charge is for, shown on the Pix. |
| `date` | string | Não | Price the late fee for this day (today or later). Omitted, today. |

#### `woovi_loan_simulate`

Simulate a loan. Prices a plan for a borrower: principal, term and period in, installment plan and total cost out. An `APPROVED` simulation can be contracted with `POST /api/v1/loan/operation` until ` _(POST /api/woovi/loan/simulate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Sim | Borrower document (CPF or CNPJ), with or without mask. |
| `amount` | integer | Sim | Principal, in cents. Outside the allowed range the simulation answers `REFUSED` with `BELOW_MINIMUM` or `ABOVE_CEILING`. |
| `installmentNumber` | integer | Sim | Number of installments. |
| `period` | string | Não | Installment period. (WEEKLY, MONTHLY) |
| `correlationID` | string | Não | Your identifier. The same correlationID returns the stored simulation instead of pricing again. |

#### `woovi_partner_affiliate_list`

Get every affiliate company that is managed by you. _(POST /api/woovi/partner/affiliate/list)_

#### `woovi_partner_company_create`

Create a pre registration with a partner reference (your company). _(POST /api/woovi/partner/company/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `preRegistration` | object | Não |  |
| `user` | object | Não |  |

#### `woovi_partner_company_get`

Get an specific preregistration via taxID param. _(POST /api/woovi/partner/company/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `taxID` | string | Sim | The raw tax ID from the preregistration that you want to get. |

#### `woovi_partner_company_list`

Get every preregistration that is managed by you. _(POST /api/woovi/partner/company/list)_

#### `woovi_payment_approve`

MOVE DINHEIRO. Pix Out, passo 2 de 2: paga o pedido criado em woovi_payment_create. Só depois do sim explícito do usuário para destino e valor. Approve a Payment Request. Endpoint to approve a payment _(POST /api/woovi/payment/approve)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | the correlation ID of the payment to be approved |

#### `woovi_payment_create`

Pix Out, passo 1 de 2: só CRIA o pedido de pagamento, nenhum dinheiro sai. _(POST /api/woovi/payment/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | string | Sim | type of the payment (PIX_KEY, QR_CODE, MANUAL, BOLETO) |
| `value` | number | Não | value of the requested payment in cents [só em: Pix key, QR Code, Manual] |
| `destinationAlias` | string | Não | the pix key the payment should be sent to. Format per type: CPF and CNPJ with digits only; PHONE in E.164, `+` with the country code (`55` for Brazil), the area code and the number (e.g. `+5511912345684`); EMAIL; RANDOM as the 36-char UUID. See https://developers.woovi.com/docs/payment/pix-key-format [só em: Pix key] |
| `destinationAliasType` | string | Não | The type of the Pix key. **Required when the key is a valid CPF that is also a Brazilian mobile number** (11 digits, e.g. `11912345684`): the key could be either, so a request without `destinationAliasType` is rejected with `400`. Send `CPF` with the 11 digits, or `PHONE` with the number in E.164 (`+5511912345684`). For any other key it is optional, and always sending it is recommended. Always send it. [só em: Pix key] (CPF, CNPJ, EMAIL, PHONE, RANDOM) |
| `correlationID` | string | Sim | a unique identifier for your payment |
| `pixKeyEndToEndId` | string | Não | the end to end id of the pix key used for track pix key consultations [só em: Pix key, Manual] |
| `comment` | string | Não | the comment that will be sent alongside your payment [só em: Pix key, QR Code, Boleto] |
| `metadata` | object | Não | additional metadata for the payment (max 30 keys) |
| `qrCode` | string | Não | the BR Code (Pix QR Code) string to be paid. The system will decode it and extract the destination and value automatically [só em: QR Code] |
| `sourceAccountId` | string | Não | optional source account ID to use for the payment [só em: QR Code, Boleto] |
| `psp` | string | Não | the PSP (Payment Service Provider) identifier [só em: Manual] |
| `holder` | object | Não | [só em: Manual] |
| `account` | object | Não | [só em: Manual] |
| `boletoBarcode` | string | Não | the boleto barcode to be paid (44, 47 or 48 digits). The amount, due date and beneficiary are resolved from the validated boleto, so value and destination are not sent in the body [só em: Boleto] |

#### `woovi_payment_get`

Get one Payment Escopo exigido na credencial: PAYMENT_GET. _(POST /api/woovi/payment/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | payment ID or correlation ID |

#### `woovi_payment_list`

Get a list of payments Escopo exigido na credencial: PAYMENT_GET_LIST. _(POST /api/woovi/payment/list)_

#### `woovi_pix_auth_create`

Create a Pix authentication for a CPF or CNPJ. _(POST /api/woovi/pix/auth/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Your unique identifier for this validation. |
| `taxID` | string | Sim | CPF or CNPJ to validate, with or without punctuation. |
| `name` | string | Não | Shown to the payer as the debtor of the Pix. |
| `expiresIn` | integer | Não | Seconds the Pix can be paid for. |
| `returnUrl` | string | Não | https URL the hosted page sends the payer back to once it ends. |

#### `woovi_pix_auth_get`

Get a Pix authentication. `id` is the Pix authentication `id` or your `correlationID`. Switch on _(POST /api/woovi/pix/auth/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Pix authentication id or your correlationID. |

#### `woovi_pix_key_check`

Check data from a Pix key. Get data from a Pix key if it exists. _(POST /api/woovi/pix/key/check)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Sim | The Pix key to check |

#### `woovi_pix_key_check_external`

Check data from a Pix key. Get data from a Pix key if it exists. _(POST /api/woovi/pix/key/check/external)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Sim | The Pix key to check |

#### `woovi_pix_key_create`

Create a new Pix key. Creates a new Pix key _(POST /api/woovi/pix/key/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `key` | string | Sim |  |
| `type` | string | Sim |  (CNPJ, EVP) |

#### `woovi_pix_key_delete`

Delete a Pix key. Deletes a specific Pix key, you cannot delete the default pix key _(POST /api/woovi/pix/key/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Sim | The Pix key to delete |

#### `woovi_pix_key_list`

Get all Pix keys. Retrieves a list of all Pix keys _(POST /api/woovi/pix/key/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `skip` | number | Não |  |
| `limit` | number | Não |  |

#### `woovi_pix_key_set_default`

Set a pix key as default. Set a pix key as default _(POST /api/woovi/pix/key/set/default)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Sim | The pix key to set as default |

#### `woovi_pix_key_tokens_get`

Get tokens data. Get tokens data _(POST /api/woovi/pix/key/tokens/get)_

#### `woovi_pix_key_tokens_logs`

Get token bucket logs. Get a list of token bucket operation logs _(POST /api/woovi/pix/key/tokens/logs)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `skip` | number | Não |  |
| `limit` | number | Não |  |
| `companyBankAccount` | string | Não | Filter logs by company bank account ID |

#### `woovi_pix_key_withdraw_create`

Define a chave Pix que RECEBE os saques da conta. _(POST /api/woovi/pix/key/withdraw/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Sim | The Pix key that will receive the withdrawals. Format per type: CPF and CNPJ with digits only; PHONE in E.164, `+` with the country code (`55` for Brazil), the area code and the number (e.g. `+5511912345684`); EMAIL; RANDOM as the 36-char UUID. See https://developers.woovi.com/docs/payment/pix-key-format |
| `pixKeyType` | string | Não | The type of the Pix key. **Required when the key is a valid CPF that is also a Brazilian mobile number** (11 digits, e.g. `11912345684`): the key could be either, so a request without `pixKeyType` is rejected with `400`. Send `CPF` with the 11 digits, or `PHONE` with the number in E.164 (`+5511912345684`). For any other key it is optional, and always sending it is recommended. (CPF, CNPJ, EMAIL, PHONE, RANDOM) |

#### `woovi_pix_key_withdraw_set`

Troca a chave Pix que RECEBE os saques da conta. _(POST /api/woovi/pix/key/withdraw/set)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Sim | The Pix key that will receive the withdrawals. Format per type: CPF and CNPJ with digits only; PHONE in E.164, `+` with the country code (`55` for Brazil), the area code and the number (e.g. `+5511912345684`); EMAIL; RANDOM as the 36-char UUID. See https://developers.woovi.com/docs/payment/pix-key-format |
| `pixKeyType` | string | Não | The type of the Pix key. **Required when the key is a valid CPF that is also a Brazilian mobile number** (11 digits, e.g. `11912345684`): the key could be either, so a request without `pixKeyType` is rejected with `400`. Send `CPF` with the 11 digits, or `PHONE` with the number in E.164 (`+5511912345684`). For any other key it is optional, and always sending it is recommended. (CPF, CNPJ, EMAIL, PHONE, RANDOM) |

#### `woovi_psp_list`

Get a list of PSPs (Payment Service Providers) Escopo exigido na credencial: PSP_GET_LIST. _(POST /api/woovi/psp/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ispb` | string | Não | Filter PSPs by ISPB code |
| `name` | string | Não | Filter PSPs by name |
| `compe` | string | Não | Filter PSPs by COMPE code |

#### `woovi_qrcode_static_create`

Create a new Pix QrCode Static. _(POST /api/woovi/qrcode/static/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `name` | string | Sim | Name of this pix qrcode |
| `correlationID` | string | Não | Your correlation ID to keep track of this qrcode |
| `value` | number | Não | Value in cents of this qrcode |
| `comment` | string | Não | Comment to be added in infoPagador |
| `pixKey` | string | Não | The pix key that this qrcode is associated with |

#### `woovi_qrcode_static_delete`

Delete a Pix QrCode Static. Endpoint to delete a Pix QrCode Static Escopo exigido na credencial: PIX_QRCODE_DELETE. _(POST /api/woovi/qrcode/static/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | QrCode ID, correlationID or identifier |

#### `woovi_qrcode_static_get`

Get one Pix QrCode Escopo exigido na credencial: PIX_QRCODE_GET. _(POST /api/woovi/qrcode/static/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | pixQrCode ID, correlation ID or emv identifier |

#### `woovi_qrcode_static_list`

Get a list of Pix QrCodes Escopo exigido na credencial: PIX_QRCODE_GET_LIST. _(POST /api/woovi/qrcode/static/list)_

#### `woovi_receipt_get`

Get a PDF document related to a payment transaction formatted as a receipt by type (pix-in, pix-out, pix-refund, ted-in, ted-out or ted-refund).. _(POST /api/woovi/receipt/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ReceiptType` | string | Sim | The ReceiptType from the payment transaction to export. (pix-in, pix-out, pix-refund, ted-in, ted-out, ted-refund) |
| `ID` | string | Sim | The transaction to export: the Pix `endToEndId` for `pix-in` and `pix-out`, the refund's own `endToEndId` (return id) for `pix-refund`, and the TED's `correlationID` or `nuop` for `ted-in`, `ted-out` and `ted-refund`. |

#### `woovi_refund_create`

MOVE DINHEIRO. Devolve um Pix recebido. correlationID é a chave de idempotência. Create a new refund. Endpoint to create a new refund for a customer Escopo exigido na credencial: REFUND_POST. _(POST /api/woovi/refund/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim |  |
| `transactionEndToEndId` | string | Sim | Your transaction ID, or endToEnd ID, to keep track of this refund |
| `correlationID` | string | Sim | Your correlation ID, unique identifier refund |
| `comment` | string | Não | Comment of this refund. Maximum length of 140 characters. |

#### `woovi_refund_get`

Get one refund Escopo exigido na credencial: REFUND_GET. _(POST /api/woovi/refund/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | refund ID or correlation ID |

#### `woovi_refund_list`

Get a list of refunds Escopo exigido na credencial: REFUND_GET_LIST. _(POST /api/woovi/refund/list)_

#### `woovi_stablecoin_beneficiary_wallet_create`

Save a beneficiary wallet. Saves a wallet as a cash-out destination, optionally with its BCB ACAM _(POST /api/woovi/stablecoin/beneficiary/wallet/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Não | One of the AppID's sub-accounts. Defaults to its most recent one. |
| `network` | string | Sim |  (POLYGON, ETHEREUM, BASE, CELO, TRON, BNB) |
| `address` | string | Sim | EVM (0x…, checksum or lowercase) or TRON (T…) address. |
| `label` | string | Não |  |
| `qualification` | object | Não | BCB ACAM 212 qualification of a wallet (the destination of a send, or a wallet that sent a deposit). Validated before the provider is called:  | isSelfCustody | beneficiaryCountry | Also required                 | Not allowed   | |---------------|--------------------|-------------------------------|---------------| | true          | BR (default)       | beneficiaryName               | custodianName, purposeCode | | true          | other              | beneficiaryName, purposeCode  | custodianName | | false         | BR                 | beneficiaryName, custodianName | purposeCode  | | false         | other              | beneficiaryName, custodianName, purposeCode | — |  An invalid qualification is a `400` whose `path` names the field, e.g. `destinationWalletQualification.purposeCode`.  |

#### `woovi_stablecoin_beneficiary_wallet_delete`

Remove a saved beneficiary wallet. _(POST /api/woovi/stablecoin/beneficiary/wallet/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `id` returned when listing or saving the wallet. |
| `subAccountId` | string | Não | Narrows to one of the AppID's sub-accounts. Defaults to its most recent one. |

#### `woovi_stablecoin_beneficiary_wallet_enforcement`

Only allow sends to saved beneficiary wallets. _(POST /api/woovi/stablecoin/beneficiary/wallet/enforcement)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Não | One of the AppID's sub-accounts. Defaults to its most recent one. |
| `enforce` | boolean | Sim |  |

#### `woovi_stablecoin_beneficiary_wallet_list`

List your saved beneficiary wallets. _(POST /api/woovi/stablecoin/beneficiary/wallet/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Não | Narrows to one of the AppID's sub-accounts. Defaults to its most recent one. |
| `network` | string | Não |  (POLYGON, ETHEREUM, BASE, CELO, TRON, BNB) |
| `qualificationStatus` | string | Não |  (QUALIFIED, PENDING) |

#### `woovi_stablecoin_beneficiary_wallet_qualify`

Qualify a saved beneficiary wallet. _(POST /api/woovi/stablecoin/beneficiary/wallet/qualify)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `id` returned when listing or saving the wallet. |
| `subAccountId` | string | Não | Narrows to one of the AppID's sub-accounts. Defaults to its most recent one. |
| `isSelfCustody` | boolean | Sim | Whether the beneficiary controls the wallet's keys. |
| `beneficiaryName` | string | Sim | Name of the wallet's beneficiary. |
| `beneficiaryCountry` | string | Não | Uppercase ISO 3166-1 alpha-2 code (see `GET /api/v1/stablecoin/qualification-options`). Required when `isSelfCustody` is false; defaults to `BR` for self-custody.  |
| `custodianName` | string | Não | Exchange or institution holding the wallet. Required when `isSelfCustody` is false; not allowed otherwise.  |
| `purposeCode` | string | Não | BCB purpose code (see `GET /api/v1/stablecoin/qualification-options`; never hard-code the list). Required when `beneficiaryCountry` is not `BR`; not allowed when it is.  |

#### `woovi_stablecoin_deposit_approve`

MOVE DINHEIRO. Passo 2 de 2: liquida o depósito em stablecoin criado em woovi_stablecoin_deposit_create (debita o BRL da conta e entrega a stablecoin). Depois de executada, a operação não se desfaz. A _(POST /api/woovi/stablecoin/deposit/approve)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationId` | string | Sim | The correlationId supplied when the deposit was created. |

#### `woovi_stablecoin_deposit_create`

Passo 1 de 2: só CRIA o depósito em stablecoin. _(POST /api/woovi/stablecoin/deposit/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `inputCurrency` | string | Não |  (BRL) |
| `inputPaymentMethod` | string | Não |  (PIX) |
| `value` | number | Não | Amount paid to the provider, in cents (BRL). The Woovi fee is charged ON TOP of it, so the account is debited `value` + `wooviFee`. Prefer `grossAmount`, which debits exactly the amount you ask for. Send one of the two, never both.  |
| `grossAmount` | number | Não | All-in amount to debit, in cents (BRL). The Woovi fee is taken OUT of it and the remainder is paid to the provider, so the account is debited exactly this value. Send one of `value` or `grossAmount`, never both. [só em: variante 1] |
| `currency` | string | Sim | Stablecoin to receive. (USDT, USDC, BRLA) |
| `network` | string | Não | Network to receive the stablecoin on. Defaults to POLYGON. Must be supported for the chosen currency.  (POLYGON, ETHEREUM, BASE, CELO, TRON, BNB) |
| `subAccountId` | string | Não | Sub-account this call runs on. Optional — the one linked to the AppID bank account answers when omitted. Must belong to that bank account or to another OPEN account of the same company under the same taxID, otherwise 400 STABLE_SUBACCOUNT_NOT_ALLOWED. |
| `correlationId` | string | Sim | Unique identifier for idempotency. Optional. |
| `destinationWalletAddress` | string | Não | Explicit destination wallet address for the stablecoin. Optional. |
| `destinationWalletQualification` | string | Não | BCB ACAM 212 qualification of `destinationWalletAddress` (only with it). Without it, the qualification stored on the matching whitelist entry is used; without either, the provider applies its defaults, which may not describe the real wallet.  |
| `purposeCode` | string | Não | BCB purpose of the operation (ACAM 212 "fato natural", 5 digits), forwarded to the provider quote. Optional for now; the provider requires it on USD deposits from 2026-11-01 and holds deposits without one from 2026-11-15 (see `GET /api/v1/stablecoin/purpose-code-requests`). An invalid value answers 400. [só em: variante 2] |

#### `woovi_stablecoin_kyb_usd_document_upload_url`

Get a pre-signed URL to upload a KYB USD supporting document. _(POST /api/woovi/stablecoin/kyb/usd/document/upload/url)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | string | Sim | Which KYB USD slot the uploaded file fills.  | Value | Provider document | |---|---| | `PROOF_OF_REVENUE` | `PROOF-OF-REVENUE` | | `PROOF_OF_FINANCIAL_CAPACITY` | `PROOF-OF-FINANCIAL-CAPACITY` | | `PROOF_OF_ADDRESS_COMPANY` | `PROOF-OF-ADDRESS-COMPANY` |  (PROOF_OF_REVENUE, PROOF_OF_FINANCIAL_CAPACITY, PROOF_OF_ADDRESS_COMPANY) |
| `fileName` | string | Sim | Original file name. Sanitized before it becomes the object key. |
| `mimeType` | string | Sim | Content type of the file. Signed into the upload URL: the `PUT` must send exactly this `Content-Type`. (application/pdf, image/jpeg, image/png, image/webp) |

#### `woovi_stablecoin_kyb_usd_get`

Read the KYB USD (fiat rail) state of the company subaccount. _(POST /api/woovi/stablecoin/kyb/usd/get)_

#### `woovi_stablecoin_kyb_usd_submit`

Submit KYB USD (fiat rail) for a confirmed stablecoin subaccount. _(POST /api/woovi/stablecoin/kyb/usd/submit)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Sim | Provider subaccount id that already completed KYB Level 1. |
| `businessType` | string | Sim | Bridge business type for the USD rail. (cooperative, corporation, llc, other, partnership, sole_prop, trust) |
| `businessIndustries` | string[] | Sim | Industries the company operates in. At least one is required. Pick from the enum — the API maps each id to the provider's industry code; when none fits, send `OTHER`.  (SOFTWARE, ECOMMERCE, PROFESSIONAL_SERVICES, MARKETING, FOOD, HEALTH, EDUCATION, LOGISTICS, CONSTRUCTION, FINANCIAL, OTHER) |
| `website` | string | Não | Company website. Required only when it was not captured at KYB Level 1.  |
| `proofOfRevenue` | object|object[] | Não | One uploaded file, or a list of them for the same slot. With a list the first entry is the document the provider verification is opened on and the remaining ones are pushed to the subaccount document store as supporting evidence. Maximum 10. |
| `proofOfFinancialCapacity` | object|object[] | Não | One uploaded file, or a list of them for the same slot. With a list the first entry is the document the provider verification is opened on and the remaining ones are pushed to the subaccount document store as supporting evidence. Maximum 10. |
| `proofOfAddressCompany` | object|object[] | Não | One uploaded file, or a list of them for the same slot. With a list the first entry is the document the provider verification is opened on and the remaining ones are pushed to the subaccount document store as supporting evidence. Maximum 10. |
| `proofOfRevenueUrl` | string | Não | HTTPS URL of the proof-of-revenue document (PDF/image). Downloaded by the API and uploaded to the provider as `PROOF-OF-REVENUE`.  |
| `proofOfFinancialCapacityUrl` | string | Não | HTTPS URL of the proof-of-financial-capacity document (PDF/image). Uploaded as `PROOF-OF-FINANCIAL-CAPACITY` and submitted for verification; the KYB USD is requested on top of that attempt without waiting for it to be `APPROVED`.  |
| `proofOfAddressCompanyUrl` | string | Não | Optional HTTPS URL of the company proof-of-address document (PDF/image). Uploaded as `PROOF-OF-ADDRESS-COMPANY` and submitted for verification to raise operating limits.  |

#### `woovi_stablecoin_limit_document_upload_url`

Get a pre-signed URL to upload a limit-increase document. _(POST /api/woovi/stablecoin/limit/document/upload/url)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `type` | string | Sim | Category of the supporting document (comprovante): `PROOF_OF_FINANCIAL_CAPACITY` (proof of financial capacity — bank statements of the UBO/partner), `PROOF_OF_ADDRESS_COMPANY` (company registered-address proof) or `PROOF_OF_ADDRESS_UBO` (UBO/partner residence-address proof). (PROOF_OF_FINANCIAL_CAPACITY, PROOF_OF_ADDRESS_COMPANY, PROOF_OF_ADDRESS_UBO) |
| `fileName` | string | Sim | Original file name. Sanitized before it becomes the object key. |
| `mimeType` | string | Sim | Content type of the file. Signed into the upload URL: the `PUT` must send exactly this `Content-Type`. (application/pdf, image/jpeg, image/png, image/webp) |

#### `woovi_stablecoin_limit_get`

Read the monthly limits of the AppID sub-account, live from the provider. _(POST /api/woovi/stablecoin/limit/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Não | Sub-account this call runs on. Optional — the one linked to the AppID bank account answers when omitted. Must belong to that bank account or to another OPEN account of the same company under the same taxID, otherwise 400 STABLE_SUBACCOUNT_NOT_ALLOWED. |

#### `woovi_stablecoin_limit_request_create`

Request a higher monthly stablecoin limit. _(POST /api/woovi/stablecoin/limit/request/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `desiredMonthlyLimit` | integer | Sim | Requested monthly limit, in BRL cents. |
| `description` | string | Não | Free-text justification shown to the analyst. |
| `documents` | object[] | Sim |  |

#### `woovi_stablecoin_limit_request_document_add`

Add a supporting document to a limit-increase request. _(POST /api/woovi/stablecoin/limit/request/document/add)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `limitRequestId` | string | Sim | The `limitRequestId` returned when the request was created. |
| `type` | string | Sim | Category of the supporting document (comprovante): `PROOF_OF_FINANCIAL_CAPACITY` (proof of financial capacity — bank statements of the UBO/partner), `PROOF_OF_ADDRESS_COMPANY` (company registered-address proof) or `PROOF_OF_ADDRESS_UBO` (UBO/partner residence-address proof). (PROOF_OF_FINANCIAL_CAPACITY, PROOF_OF_ADDRESS_COMPANY, PROOF_OF_ADDRESS_UBO) |
| `bucketName` | string | Sim |  |
| `path` | string | Sim |  |
| `fileName` | string | Não |  |
| `mimeType` | string | Não |  |

#### `woovi_stablecoin_limit_request_get`

Get a limit-increase request. Returns the request, its documents and how far the delivery to the KYB _(POST /api/woovi/stablecoin/limit/request/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `limitRequestId` | string | Sim | The `limitRequestId` returned when the request was created. |

#### `woovi_stablecoin_limit_request_list`

List the company limit-increase requests. _(POST /api/woovi/stablecoin/limit/request/list)_

#### `woovi_stablecoin_payout_approve`

MOVE DINHEIRO. Passo 2 de 2: vende a stablecoin do saldo e manda o BRL por Pix para a chave do payout criado em woovi_stablecoin_payout_create. Depois de executada, a operação não se desfaz. Approve a _(POST /api/woovi/stablecoin/payout/approve)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationId` | string | Sim | The `correlationId` sent when creating the payout. |

#### `woovi_stablecoin_payout_create`

Passo 1 de 2: só CRIA a venda de stablecoin com envio do BRL por Pix (fica PENDING, nada sai). _(POST /api/woovi/stablecoin/payout/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim | Target Pix amount in BRL cents (ex. 10000 = R$ 100,00). |
| `currency` | string | Sim | INTERNAL float asset to debit (amount from quote). (USDT, USDC, BRLA) |
| `pixKey` | string | Sim | Destination Pix key. Format per type: CPF and CNPJ with digits only; PHONE in E.164, `+` with the country code (`55` for Brazil), the area code and the number (e.g. `+5511912345684`); EMAIL; RANDOM as the 36-char UUID. See https://developers.woovi.com/docs/payment/pix-key-format |
| `pixKeyType` | string | Não | The type of the Pix key. **Required when the key is a valid CPF that is also a Brazilian mobile number** (11 digits, e.g. `11912345684`): the key could be either, so a request without `pixKeyType` is rejected with `400`. Send `CPF` with the 11 digits, or `PHONE` with the number in E.164 (`+5511912345684`). For any other key it is optional, and always sending it is recommended. (CPF, CNPJ, EMAIL, PHONE, RANDOM) |
| `correlationId` | string | Sim | Optional idempotency key echoed back on the response. |
| `pixMessage` | string | Não | Optional Pix message sent with the transfer. |

#### `woovi_stablecoin_payout_get`

Get the current status of a payout. _(POST /api/woovi/stablecoin/payout/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `payoutId` | string | Sim | The `payoutId` returned by the create call. |

#### `woovi_stablecoin_payout_list`

List payouts, or get one by correlationId. _(POST /api/woovi/stablecoin/payout/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationId` | string | Não | The idempotency key sent on create. Returns a single payout instead of a list.  |
| `status` | string | Não | Only payouts in this status. (PENDING, PROCESSING, COMPLETED, FAILED) |
| `isRefunded` | string | Não | `true` lists only settled payouts that were returned; `false` only those that were not.  (true, false) |
| `start` | string | Não | Only payouts created at or after this ISO date. |
| `end` | string | Não | Only payouts created at or before this ISO date. |
| `skip` | integer | Não | Documents to skip. Capped at 10000 — page deeper with `start`/`end`, since past that MongoDB walks the index for every skipped document.  |
| `limit` | integer | Não | Page size. Values above 100 are capped at 100. |

#### `woovi_stablecoin_payout_quote`

Quote an INTERNAL balance off-ramp to BRL via Pix. _(POST /api/woovi/stablecoin/payout/quote)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim | Target Pix amount in BRL cents (ex. 10000 = R$ 100,00). |
| `currency` | string | Sim | INTERNAL float asset to debit (amount returned on the quote). (USDT, USDC, BRLA) |

#### `woovi_stablecoin_purpose_request_answer`

Answer a purpose code request. _(POST /api/woovi/stablecoin/purpose/request/answer)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `id` from the list. |
| `purposeCode` | string | Sim | BCB purpose of the operation ("fato natural", Resolution BCB 277 / ACAM 212), five digits. The list is published by the provider; the value is only shape-checked here and the provider is the authority on whether it fits the operation. |

#### `woovi_stablecoin_purpose_request_list`

List purpose code requests. Tickets and incoming deposits the provider needs the BCB purpose of the _(POST /api/woovi/stablecoin/purpose/request/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `status` | string | Não | Only requests in this status. Omit for all. (PENDING, RESOLVED, FAILED) |
| `limit` | integer | Não |  |
| `cursor` | string | Não | The `cursor` of the previous page. |

#### `woovi_stablecoin_qualification_options`

List the BCB purpose codes and countries for a wallet qualification. _(POST /api/woovi/stablecoin/qualification/options)_

#### `woovi_stablecoin_quote`

Get a stablecoin quote without creating a deposit. _(POST /api/woovi/stablecoin/quote)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `inputCurrency` | string | Não |  (BRL, USD) |
| `inputPaymentMethod` | string | Não | WIRE or ACH is required with USD. BRL uses PIX. (PIX, WIRE, ACH) |
| `subAccountId` | string | Não | For USD, must belong to the AppID bank account. |
| `purposeCode` | string | Não | USD only. BCB purpose of the operation (ACAM 212 "fato natural", 5 digits), forwarded to the provider quote. Optional for now; the provider requires it from 2026-11-01. An invalid value answers 400. |
| `network` | string | Não |  (POLYGON, ETHEREUM, BASE, CELO, TRON, BNB) |
| `value` | number | Não | Legacy model: amount paid to the provider, in cents (BRL), with the Woovi fee charged on top. Send this or `grossAmount`, never both.  |
| `grossAmount` | number | Não | All-in model: total to debit, in cents (BRL). The Woovi fee comes out of it. Send this or `value`, never both.  |
| `currency` | string | Não | Stablecoin to receive. Defaults to USDT. (USDT, USDC, BRLA) |

#### `woovi_stablecoin_sender_wallet_list`

List the wallets that sent crypto to your sub-accounts. _(POST /api/woovi/stablecoin/sender/wallet/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `qualificationStatus` | string | Não |  (PENDING, QUALIFIED) |
| `subAccountId` | string | Não |  |
| `limit` | integer | Não |  |
| `cursor` | string | Não | The `cursor` of the previous page. |

#### `woovi_stablecoin_sender_wallet_qualify`

Qualify a wallet that sent crypto to your sub-account. _(POST /api/woovi/stablecoin/sender/wallet/qualify)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `id` returned by `GET /api/v1/stablecoin/deposit-sender-wallets`. |
| `isSelfCustody` | boolean | Sim | Whether the beneficiary controls the wallet's keys. |
| `beneficiaryName` | string | Sim | Name of the wallet's beneficiary. |
| `beneficiaryCountry` | string | Não | Uppercase ISO 3166-1 alpha-2 code (see `GET /api/v1/stablecoin/qualification-options`). Required when `isSelfCustody` is false; defaults to `BR` for self-custody.  |
| `custodianName` | string | Não | Exchange or institution holding the wallet. Required when `isSelfCustody` is false; not allowed otherwise.  |
| `purposeCode` | string | Não | BCB purpose code (see `GET /api/v1/stablecoin/qualification-options`; never hard-code the list). Required when `beneficiaryCountry` is not `BR`; not allowed when it is.  |

#### `woovi_stablecoin_subaccount_balances`

Read the INTERNAL balances of a subaccount's float. _(POST /api/woovi/stablecoin/subaccount/balances)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Sim | Provider subaccount id (`subAccountId`, not the Woovi `id`). |

#### `woovi_stablecoin_subaccount_create`

Request a new stablecoin subaccount (KYB). _(POST /api/woovi/stablecoin/subaccount/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `accountRegisterId` | string | Não | The account register id whose KYC data backs the KYB. Must belong to the authenticated company. Defaults to the account register of the bank account behind the AppID. |
| `companyBankAccountId` | string | Não | Company bank account to associate with the subaccount. Defaults to the bank account configured on the AppID, then to the company's default bank account. |

#### `woovi_stablecoin_subaccount_get`

Get a stablecoin subaccount by id. _(POST /api/woovi/stablecoin/subaccount/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Sim | The provider subaccount id. |

#### `woovi_stablecoin_subaccount_list`

List a company's stablecoin subaccounts. _(POST /api/woovi/stablecoin/subaccount/list)_

#### `woovi_stablecoin_subaccount_wallets`

List the deposit addresses of a subaccount's float. _(POST /api/woovi/stablecoin/subaccount/wallets)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `subAccountId` | string | Sim | Provider subaccount id (`subAccountId`, not the Woovi `id`). |

#### `woovi_stablecoin_swap_create`

MOVE DINHEIRO. Converte uma stablecoin em outra no saldo e, com network + destinationWalletAddress, envia o resultado on-chain para essa carteira, em uma chamada só. Depois de executada, a operação nã _(POST /api/woovi/stablecoin/swap/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim | Amount to swap, in cents of the source asset. |
| `from` | string | Sim | Source asset to spend. (USDT, USDC, BRLA) |
| `to` | string | Sim | Destination asset to receive. (USDT, USDC, BRLA) |
| `network` | string | Não | Deliver the output on this chain instead of crediting the INTERNAL balance. Must be sent together with `destinationWalletAddress`. Supported per asset — USDT: POLYGON, ETHEREUM, CELO, TRON, BNB; USDC: POLYGON, ETHEREUM, BASE, CELO, BNB; BRLA: POLYGON, ETHEREUM, BASE, CELO.  (POLYGON, ETHEREUM, BASE, CELO, TRON, BNB) |
| `destinationWalletAddress` | string | Não | External address that receives the output. Must be sent together with `network`.  |
| `destinationWalletQualification` | string | Não | BCB ACAM 212 qualification of `destinationWalletAddress` (only with it). Without it, the qualification stored on the matching whitelist entry is used; without either, the provider applies its defaults, which may not describe the real wallet.  |
| `subAccountId` | string | Não | Sub-account this call runs on. Optional — the one linked to the AppID bank account answers when omitted. Must belong to that bank account or to another OPEN account of the same company under the same taxID, otherwise 400 STABLE_SUBACCOUNT_NOT_ALLOWED. |
| `correlationId` | string | Sim | Optional idempotency key echoed back on the response. |

#### `woovi_stablecoin_swap_find`

Get the current status of a swap by correlationId. _(POST /api/woovi/stablecoin/swap/find)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationId` | string | Sim | The idempotency key sent on create. |

#### `woovi_stablecoin_swap_get`

Get the current status of a swap. _(POST /api/woovi/stablecoin/swap/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `swapId` | string | Sim | The `swapId` returned by the create call. |

#### `woovi_stablecoin_swap_quote`

Get a stablecoin swap quote without creating a swap. _(POST /api/woovi/stablecoin/swap/quote)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim | Amount to quote, in cents of the source asset. Must be positive. |
| `from` | string | Sim | Source asset to spend. (USDT, USDC, BRLA) |
| `to` | string | Sim | Destination asset to receive. (USDT, USDC, BRLA) |
| `network` | string | Não | Quote the on-chain delivery leg too, instead of stopping at the INTERNAL balance.  (POLYGON, ETHEREUM, BASE, CELO, TRON, BNB) |

#### `woovi_stablecoin_wallet_list`

Endereços on-chain para enviar USDT/USDC/BRLA ao saldo cripto da conta. _(POST /api/woovi/stablecoin/wallet/list)_

#### `woovi_statement_get`

Get statement by company. Retrieves the statement/ledger entries for a company's bank account Escopo exigido na credencial: STATEMENT_GET. _(POST /api/woovi/statement/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `start` | string | Não | Start date used in the query. Complies with RFC 3339. |
| `end` | string | Não | End date used in the query. Complies with RFC 3339. |
| `skip` | number | Não |  |
| `limit` | number | Não |  |
| `companyBankAccount` | string | Não | Read the statement of another bank account of your company instead of the one linked to the appID. Only a MASTER application of a company with the MASTER_APP_READ_ANY_ACCOUNT feature can use it. Use the accountId returned by GET /api/v1/account. |

#### `woovi_subaccount_create`

Create a subaccount Escopo exigido na credencial: SUBACCOUNT_POST. _(POST /api/woovi/subaccount/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `pixKey` | string | Não | The pix key for the sub account. Format per type: CPF and CNPJ with digits only; PHONE in E.164, `+` with the country code (`55` for Brazil), the area code and the number (e.g. `+5511912345684`); EMAIL; RANDOM as the 36-char UUID. See https://developers.woovi.com/docs/payment/pix-key-format |
| `pixKeyType` | string | Não | The type of the Pix key. **Required when the key is a valid CPF that is also a Brazilian mobile number** (11 digits, e.g. `11912345684`): the key could be either, so a request without `pixKeyType` is rejected with `400`. Send `CPF` with the 11 digits, or `PHONE` with the number in E.164 (`+5511912345684`). For any other key it is optional, and always sending it is recommended. (CPF, CNPJ, EMAIL, PHONE, RANDOM) |
| `name` | string | Não | Name of the sub account |

#### `woovi_subaccount_credit`

MOVE DINHEIRO. Tira da conta principal e credita na subconta. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_ge _(POST /api/woovi/subaccount/credit)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Pix key registered to the subaccount |
| `value` | number | Sim | Amount to credit to the account |
| `description` | string | Não | Optional description for the credit operation |

#### `woovi_subaccount_debit`

MOVE DINHEIRO. Tira da subconta e manda para a conta principal. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_ _(POST /api/woovi/subaccount/debit)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Pix key registered to the subaccount |
| `value` | number | Sim | Amount to debit from the account |
| `description` | string | Não | Optional description for the debit operation |

#### `woovi_subaccount_delete`

Delete a Sub Account. Deletes a Sub Account if it has no remaining balance Escopo exigido na credencial: SUBACCOUNT_DELETE. _(POST /api/woovi/subaccount/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Pix key registered to the subaccount |

#### `woovi_subaccount_get`

Get subaccount details Escopo exigido na credencial: SUBACCOUNT_GET. _(POST /api/woovi/subaccount/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | pix key registered to the subaccount |

#### `woovi_subaccount_list`

Get a list of subaccounts Escopo exigido na credencial: SUBACCOUNT_GET_LIST. _(POST /api/woovi/subaccount/list)_

#### `woovi_subaccount_statement_get`

Get Sub Account statement. Returns the ledger entries (statement) for a specific subaccount. Escopo exigido na credencial: SUBACCOUNT_STATEMENT_GET. _(POST /api/woovi/subaccount/statement/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | Pix key registered to the subaccount |
| `skip` | integer | Não | Number of entries to skip for pagination |
| `limit` | integer | Não | Maximum number of entries to return |
| `start` | string | Não | Start date for filtering entries (ISO 8601 format) |
| `end` | string | Não | End date for filtering entries (ISO 8601 format) |

#### `woovi_subaccount_transfer`

MOVE DINHEIRO. Transfere entre subcontas. correlationID é a chave de idempotência. Transfer between subaccounts. Transfer between subaccounts Escopo exigido na credencial: SUBACCOUNT_TRANSFER_POST. _(POST /api/woovi/subaccount/transfer)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim | The value of the transfer in cents |
| `fromPixKey` | string | Sim | The transfer origin pix key |
| `fromPixKeyType` | string | Sim | The transfer origin pix key type (CPF, CNPJ, EMAIL, PHONE, RANDOM) |
| `toPixKey` | string | Sim | The transfer destination pix key |
| `toPixKeyType` | string | Sim | The transfer destination pix key type (CPF, CNPJ, EMAIL, PHONE, RANDOM) |
| `correlationID` | string | Sim | Your correlation ID to keep track of this transfer |

#### `woovi_subaccount_withdraw`

MOVE DINHEIRO. Saca o saldo da subconta para a chave Pix dela. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_g _(POST /api/woovi/subaccount/withdraw)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | pix key registered to the subaccount |
| `value` | number | Não | Value of the withdrawal in cents if want to make a partial withdrawal |

#### `woovi_subscription_cancel`

Cancel an Subscription Escopo exigido na credencial: SUBSCRIPTION_CANCEL_PUT. _(POST /api/woovi/subscription/cancel)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The globalID or correlationID of the subscription. |

#### `woovi_subscription_create`

Create a new Subscription. Endpoint to create a new Subcription Escopo exigido na credencial: SUBSCRIPTION_POST. _(POST /api/woovi/subscription/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `customer` | object | Sim | Customer of this subscription |
| `value` | number | Sim | Value in cents of this subscription |
| `name` | string | Não | Name of the subscription |
| `comment` | string | Não | Comment to be show in QR Code |
| `dayGenerateCharge` | number|string | Não |  |
| `frequency` | string | Não | Frequency of the subscription — the interval between charges (defaults to `MONTHLY` when omitted):   - `WEEKLY`: every week   - `MONTHLY`: every month   - `BIMONTHLY`: every 2 months   - `QUARTERLY`: every 3 months (trimestral)   - `SEMIANNUALLY`: every 6 months   - `ANNUALLY`: every 12 months For Pix Automático (`type: PIX_RECURRING`), only the frequencies allowed by the Central Bank apply: `WEEKLY`, `MONTHLY`, `QUARTERLY`, `SEMIANNUALLY` and `ANNUALLY` (`BIMONTHLY` is not supported).  (WEEKLY, MONTHLY, BIMONTHLY, QUARTERLY, SEMIANNUALLY, ANNUALLY) |
| `type` | string | Sim | Type of the subscription (PIX_RECURRING, RECURRENT) |
| `dayDue` | number | Não | Days that the charge will take to expire from the generation day. |
| `installmentCount` | number | Não | number of installments (optional) |
| `correlationID` | string | Sim | Your correlation ID to keep track of this subscription |
| `additionalInfo` | object[] | Não |  |
| `pixRecurringOptions` | object | Não | Pix automatic options |
| `chargeType` | string | Não | Charge method used for each charge generated by the subscription (defaults to `DYNAMIC` when omitted):   - `DYNAMIC`: a standard Pix charge.   - `OVERDUE`: a Pix charge with a due date (supports interest and fine).   - `BOLETO`: each charge is issued as a boleto, which can also be paid through its Pix QR Code. Requires the boleto feature enabled for your account — talk to our support. Only applies to `type: RECURRENT` subscriptions; it is ignored for Pix Automático (`type: PIX_RECURRING`).  (DYNAMIC, OVERDUE, BOLETO) |

#### `woovi_subscription_get`

Get one subscription Escopo exigido na credencial: SUBSCRIPTION_GET. _(POST /api/woovi/subscription/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The globalID or correlationID of the subscription. |

#### `woovi_subscription_list`

Get a list of subscriptions Escopo exigido na credencial: SUBSCRIPTION_GET_LIST. _(POST /api/woovi/subscription/list)_

#### `woovi_subscription_payment_book`

Generate the payment book (carnê) of a subscription. _(POST /api/woovi/subscription/payment/book)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | The `globalID` or the id of the subscription. Unlike the other subscription endpoints, this one does not accept a `correlationID`.  |
| `month` | integer | Sim | Last month the booklet reaches, `1`–`12`. Required.  |
| `year` | integer | Sim | Last year the booklet reaches. Required, and limited to the current year or the next one — a later year is answered with `400`, it is not truncated to the ceiling. A month/year already past is accepted and simply yields fewer slips.  |

#### `woovi_ted_get`

Get a TED. Returns one TED of your company, incoming or outgoing, by the _(POST /api/woovi/ted/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Your identifier for the TED |

#### `woovi_ted_list`

Get a list of TEDs. TEDs of your company, newest first. Incoming and outgoing TEDs are in the _(POST /api/woovi/ted/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `skip` | number | Não | Records to skip. Defaults to 0. |
| `limit` | number | Não | Page size, 1 to 100. Defaults to 100. |
| `status` | string | Não | Filter by TED status (PENDING, SCHEDULED, PROCESSING, COMPLETED, FAILED, REFUNDED) |
| `type` | string | Não | Filter by TED type (TED_IN, TED_OUT, TED_REFUND_RECEIVED, TED_REFUND_SENT) |
| `correlationID` | string | Não | Filter by your own identifier |
| `accountId` | string | Não | Filter by one of your accounts |
| `start` | string | Não | Start of the `createdAt` range. Complies with RFC 3339. |
| `end` | string | Não | End of the `createdAt` range. Complies with RFC 3339. |

#### `woovi_ted_refund`

MOVE DINHEIRO. Devolve ao remetente, pelo valor total, uma TED recebida. Depois de executada, a operação não se desfaz. Refund a received TED. Returns a TED your company received to its sender, for th _(POST /api/woovi/ted/refund)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | The `correlationID` of the received TED — the nuop Woovi assigned it, as the `TED_IN_CONFIRMED` webhook and `GET /api/v1/ted` show it.  |

#### `woovi_ted_send`

MOVE DINHEIRO. Envia uma TED da conta para a conta bancária informada. Depois de executada, a operação não se desfaz. correlationID é a chave de idempotência: repita o MESMO numa nova tentativa. Send _(POST /api/woovi/ted/send)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `correlationID` | string | Sim | Your identifier for this TED. Sending the same one again returns the TED that already exists, without a second debit and without a second request to the BACEN.  |
| `value` | number | Sim | Amount in centavos |
| `creditParty` | object | Sim | Who receives the TED, in the same shape as the Pix `creditParty`. |
| `clientFinality` | number | Não | Purpose of the transfer, the BACEN `FinlddCli` code the STR carries. Defaults to `10`. Any other value is refused with `400`.  - `1` Pagamento de impostos, tributos e taxas - `2` Pagamento a concessionárias de serviço público - `3` Pagamento de dividendos - `4` Pagamento de salários - `5` Pagamento de fornecedores - `6` Pagamento de honorários - `7` Pagamento de aluguéis e taxas de condomínio - `8` Pagamento de duplicatas e títulos - `9` Pagamento de mensalidade escolar - `10` Crédito em conta - `100` Depósito judicial - `101` Pensão alimentícia  (1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 100, 101) |
| `description` | string | Não | Sent to the receiving bank as the TED Hist. |

#### `woovi_transaction_get`

Get a Transaction Escopo exigido na credencial: TRANSACTION_GET. _(POST /api/woovi/transaction/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | you can use the transaction id from openpix or the endToEndId of transaction from bank |
| `companyBankAccount` | string | Não | Restrict the lookup to another bank account of your company instead of the one linked to the appID. Only a MASTER application of a company with the MASTER_APP_READ_ANY_ACCOUNT feature can use it. Use the accountId returned by GET /api/v1/account. |

#### `woovi_transaction_list`

Get a list of transactions Escopo exigido na credencial: TRANSACTION_GET_LIST. _(POST /api/woovi/transaction/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `start` | string | Não | Start date used in the query. Complies with RFC 3339. |
| `end` | string | Não | End date used in the query. Complies with RFC 3339. |
| `charge` | string | Não | You can use the charge ID or correlation ID or transaction ID of charge to get a list of transactions related of this transaction |
| `pixQrCode` | string | Não | You can use the QrCode static ID or correlation ID or identifier field of QrCode static to get a list of QrCode related of this transaction |
| `withdrawal` | string | Não | You can use the ID or EndToEndId of a withdrawal transaction to get all transactions related to the withdrawal |
| `hasWebhook` | boolean | Não | Filter transactions by webhook delivery status. Use true to get only transactions that had a successful webhook delivery (HTTP 200), or false to get transactions without successful webhook delivery. |
| `type` | string | Não | Filter transactions by type (PAYMENT, WITHDRAW, REFUND, FEE, INTERNAL_TRANSFER, BALANCE_BLOCK, BALANCE_UNBLOCK, REVERSAL) |

#### `woovi_transaction_refund_list`

Get the refunds of a transaction. _(POST /api/woovi/transaction/refund/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `endToEndId` | string | Sim | endToEndId of the original transaction that was refunded |

#### `woovi_transfer_create`

MOVE DINHEIRO. Transfere entre contas da própria empresa. correlationID é a chave de idempotência: repita o MESMO numa nova tentativa. Create a Transfer. Endpoint to to transfer values between account _(POST /api/woovi/transfer/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `value` | number | Sim | value of the transfer in cents |
| `fromPixKey` | string | Sim | the pix key of the account the value of the transfer will come out from |
| `toPixKey` | string | Sim | the pix key of the account the value of the transfer will go to |
| `correlationID` | string | Sim | your correlation ID to keep track of this transfer |

#### `woovi_webhook_create`

Create a new Webhook. Endpoint to create a new Webhook Escopo exigido na credencial: WEBHOOK_POST. _(POST /api/woovi/webhook/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `webhook` | object | Não |  |

#### `woovi_webhook_delete`

Delete a Webhook. Endpoint to delete a Webhook Escopo exigido na credencial: WEBHOOK_DELETE. _(POST /api/woovi/webhook/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | string | Sim | webhook ID |

#### `woovi_webhook_event_list`

Get a list of webhook events Escopo exigido na credencial: WEBHOOK_EVENTS_GET_LIST. _(POST /api/woovi/webhook/event/list)_

#### `woovi_webhook_ips_get`

Get a list of webhook IPs Escopo exigido na credencial: WEBHOOK_IPS_GET. _(POST /api/woovi/webhook/ips/get)_

#### `woovi_webhook_list`

Get a list of webhooks Escopo exigido na credencial: WEBHOOK_GET_LIST. _(POST /api/woovi/webhook/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `url` | string | Não | You can use the url to filter all webhooks |

#### `woovi_webhook_public_keys`

Get the public keys that verify the webhook signature. _(POST /api/woovi/webhook/public/keys)_

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_woovi` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
