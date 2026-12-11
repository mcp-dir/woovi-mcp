# Woovi

### Woovi para Claude, ChatGPT e agentes de IA

Sua conta Woovi pelo agente: cobranças Pix, clientes, assinaturas com Pix Automático, pagamentos Pix com aprovação em dois passos, saques, estornos, subcontas, chaves Pix, webhooks, notas fiscais, extrato, TED, empréstimos e stablecoins (USDT, USDC e BRLA: comprar com Pix, vender para Pix e converter). Você conecta com o AppID da sua conta Woovi, e o que cada tool pode fazer segue as permissões desse AppID.

- 📊 **185 ferramentas**
- ✏️ **Leitura e escrita**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Woovi` e **URL** `https://api.mcp.ai/p_woovi`.

### Cursor

[➕ Instalar Woovi no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=woovi&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF93b292aSJ9)

### VS Code (Copilot Chat)

[➕ Instalar Woovi no VS Code](vscode:mcp/install?name=woovi&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_woovi%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_woovi
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Qual o saldo e o extrato desta semana da minha conta Woovi?
Crie uma cobrança Pix de R$ 150 para o cliente Maria e me mande o link
Prepare um Pix de R$ 80 para esta chave e me mostre antes de pagar
```

---

## 185 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `woovi_account_data_check` | MOVE DINHEIRO. Envia um Pix de R$ 0,01 à chave ou conta para conferir o titular; a tarifa do Pix Check é cobrada mesmo se o destino recusar. Check a Pix key or a bank account with a R$ 0,01 Pix. Checks that a Pix key… |
| `woovi_account_get` | Get an Account Escopo exigido na credencial: ACCOUNT_GET. |
| `woovi_account_close` | ENCERRA a conta. Só com pedido explícito do usuário. Close an Account. Closes an Account. Notes: - Accounts with balance cannot be closed. Escopo exigido na credencial: ACCOUNT_DELETE. |
| `woovi_account_list` | Get a list of Accounts Escopo exigido na credencial: ACCOUNT_GET_LIST. |
| `woovi_account_duplicate` | Duplicates the Account. Duplicates the account associated with the authorization appId. Requires the bank account feature to be enabled. Escopo exigido na credencial: ACCOUNT_POST. |
| `woovi_account_register_get` | Get account register by CorrelationID. |
| `woovi_account_register_delete` | Delete an account registration. |
| `woovi_account_withdraw` | MOVE DINHEIRO. Saca o valor da conta para a conta bancária cadastrada. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes… |
| `woovi_anticipation_approve` | MOVE DINHEIRO. Aprova o pedido de antecipação e dispara o Pix ao beneficiário. Depois de executada, a operação não se desfaz. Approve an anticipation request. Approves a PENDING request and triggers the Pix Out to the… |
| `woovi_anticipation_balance_sync` | Bulk-sync beneficiary balances. |
| `woovi_anticipation_beneficiary_activate` | Activate a beneficiary. Reactivates a beneficiary previously deactivated. |
| `woovi_anticipation_beneficiary_deactivate` | Deactivate a beneficiary. Deactivates a beneficiary; blocks new anticipations and app login. |
| `woovi_anticipation_beneficiary_create` | Register a beneficiary. Registers a beneficiary bound to the company resolved from the app_id. Idempotent on the payout key: send `?return_existing=true` to get the existing beneficiary (200) instead of a 409. |
| `woovi_anticipation_list` | List anticipation requests. Lists the company's anticipation requests. Poll `?status=PENDING` to discover requests awaiting your approval before settlement. Requires the `anticipation.request.read` scope. Escopo exigi… |
| `woovi_anticipation_reject` | Reject an anticipation request. |
| `woovi_application_scopes_list` | List the API scope groups an application can request. |
| `woovi_boleto_transaction_list` | List boleto transactions. Lists the boleto transactions of your company, most recent first, so you can reconcile boleto receivables and payments against your own records. A transaction is either a `BOLETO_IN` — a bole… |
| `woovi_boleto_transaction_get` | Get a boleto transaction. Returns one boleto transaction of your company. The id is the `boletoTransactionID` delivered in the `BOLETO_SETTLED` webhook, so you can confirm a settlement you were notified about. Require… |
| `woovi_boleto_validate` | Validate a boleto by barcode. Validates a boleto by its barcode before paying it. This is step 1 of the Boleto OUT flow: it confirms the amount, due date and beneficiary so you can review the boleto before creating th… |
| `woovi_charge_card_checkout_create` | Create the credit card checkout of a charge. |
| `woovi_cashback_balance_get` | Get the exclusive cashback amount an user still has to receive by taxID. |
| `woovi_cashback_create` | MOVE DINHEIRO. Concede cashback a um cliente. Get or create cashback for a customer.. Create a new cashback exclusive for the customer with a given taxID. If the customer already has a pending excluisve cashback, this… |
| `woovi_charge_qrcode_image` | Get an image of Qr Code from a Charge Escopo exigido na credencial: CHARGE_IMAGE_GET. |
| `woovi_charge_get` | Get one charge Escopo exigido na credencial: CHARGE_GET. |
| `woovi_charge_update_expiration` | Edit expiration date of a charge Escopo exigido na credencial: CHARGE_PATCH. |
| `woovi_charge_delete` | Delete a charge Escopo exigido na credencial: CHARGE_DELETE. |
| `woovi_charge_list` | Get a list of charges Escopo exigido na credencial: CHARGE_GET_LIST. |
| `woovi_charge_create` | Create a new Charge. Endpoint to create a new Charge for a customer. ## Split You can split the value of a charge across other accounts by sending the `splits` array in the request body. Each item accepts: - `value`:… |
| `woovi_charge_refund_list` | Get all refunds of a charge. Endpoint to get all refunds of a charge Escopo exigido na credencial: CHARGE_REFUND_GET_LIST. Bulk support: accepts ids for batched execution. |
| `woovi_charge_refund_create` | MOVE DINHEIRO. Devolve ao pagador o valor (total ou parcial) de uma cobrança paga. correlationID é a chave de idempotência. Create a new refund for a charge. Endpoint to create a new refund for a charge Escopo exigido… |
| `woovi_company_get` | Get a Company Escopo exigido na credencial: COMPANY_GET. |
| `woovi_customer_get` | Get one customer Escopo exigido na credencial: CUSTOMER_GET. |
| `woovi_customer_update` | Update a Customer. Endpoint to update a Customer Escopo exigido na credencial: CUSTOMER_PATCH. Bulk support: accepts ids for batched execution. |
| `woovi_customer_list` | Get a list of customers Escopo exigido na credencial: CUSTOMER_GET_LIST. |
| `woovi_customer_create` | Create a new Customer. Endpoint to create a new Customer Escopo exigido na credencial: CUSTOMER_POST. |
| `woovi_emv_decode` | Parse EMV (PIX) QR code and optionally resolve COB/REC locations Escopo exigido na credencial: DECODE_EMV_POST. |
| `woovi_dispute_evidence_add` | Upload new evidence. Upload evidence files for a dispute (MED). [How to get the dispute id](https://developers.woovi.com/docs/disputa/how-add-new-evidence-in-dispute#1-obter-o-id-da-disputa) Escopo exigido na credenci… |
| `woovi_dispute_get` | Get one dispute Escopo exigido na credencial: DISPUTE_GET. |
| `woovi_dispute_list` | Get a list of disputes Escopo exigido na credencial: DISPUTE_GET_LIST. |
| `woovi_funds_recovery_cancel` | Cancel a funds recovery (MED). |
| `woovi_funds_recovery_disputes` | List the disputes related to a funds recovery (MED). |
| `woovi_funds_recovery_get` | Get one funds recovery (MED). Endpoint to get a funds recovery (MED). Use it to follow the progress of the funds recovery through the `status` and `events` fields. Escopo exigido na credencial: FUNDS_RECOVERY_GET. Bul… |
| `woovi_funds_recovery_infraction_reports` | List the infraction reports of a funds recovery (MED). |
| `woovi_funds_recovery_create` | MOVE DINHEIRO. Abre um pedido de devolução (MED) de um Pix enviado. Open a funds recovery (MED). Endpoint to open a funds recovery (MED) for a Pix transaction sent from your account. Only one funds recovery can be ope… |
| `woovi_funds_recovery_refund_solicitations` | List the refund solicitations of a funds recovery (MED). |
| `woovi_installment_charge` | Cobra uma parcela do cliente pelo Pix Automático. |
| `woovi_installment_charge_retry` | Tenta de novo cobrar uma parcela do cliente pelo Pix Automático. |
| `woovi_installment_get` | Get one installment Escopo exigido na credencial: SUBSCRIPTION_INSTALLMENT_GET. |
| `woovi_installment_list` | Get a list of installments by subscription Escopo exigido na credencial: SUBSCRIPTION_INSTALLMENT_GET_LIST. |
| `woovi_invoice_cancel` | Cancel an invoice |
| `woovi_invoice_list` | Get invoices |
| `woovi_invoice_create` | Create a new invoice |
| `woovi_invoice_integration_get` | Get the invoice integration status and config for the authenticated company |
| `woovi_invoice_integration_create` | Create or upsert the invoice integration for the authenticated company. |
| `woovi_invoice_integration_update` | Update the tax fields of the invoice integration. |
| `woovi_invoice_integration_toggle` | Activate or deactivate the invoice integration for the authenticated company |
| `woovi_invoice_integration_test` | Issue a test invoice for the invoice integration. |
| `woovi_invoice_pdf` | Get invoice PDF document |
| `woovi_invoice_xml` | Get invoice XML document |
| `woovi_kyc_bc_protection_get` | Read the BC Protege+ gate of an account register. |
| `woovi_kyc_bc_protection_resend` | Re-run the BC Protege+ verification for one tax ID. |
| `woovi_kyc_documents_list` | List the company documents of an account register. |
| `woovi_kyc_documents_add` | Attach company documents to an account register. |
| `woovi_kyc_pix_authentication_get` | Read the result of a Pix authentication ceremony. |
| `woovi_kyc_pix_authentication_create` | Create a Pix authentication ceremony for a representative. |
| `woovi_kyc_onboarding_create` | Create a KYC onboarding. Creates a new KYC onboarding for a merchant. Returns a link that should be sent to the merchant so they can fill in their registration data. The register starts in `PENDING`, with the represen… |
| `woovi_kyc_representative_documents_add` | Attach identity and selfie files to a representative. |
| `woovi_kyc_email_code_send` | Send the email code to a ceremony admin. |
| `woovi_kyc_email_code_verify` | Confirm the email code a ceremony admin received. |
| `woovi_kyc_phone_code_send` | Send the WhatsApp phone code to a ceremony admin. |
| `woovi_kyc_phone_code_verify` | Confirm the WhatsApp phone code a ceremony admin received. |
| `woovi_kyc_representatives_list` | List the representatives of an account register. |
| `woovi_kyc_representative_create` | Add a representative, optionally with its documents. |
| `woovi_kyc_rfi_get` | Read the request for information of an account register. |
| `woovi_kyc_rfi_answer` | Answer the file items of an open request for information. |
| `woovi_kyc_onboarding_submit` | Submit an account register for compliance review. |
| `woovi_kyc_validation_get` | Get a KYC validation by correlationID. |
| `woovi_kyc_validation_create` | Create a KYC validation for a Tax ID. |
| `woovi_account_limit_request_list` | List your limit requests. Returns the limit-increase requests of your company, newest first. Escopo exigido na credencial: ACCOUNT_LIMITS_GET. |
| `woovi_account_limit_request_create` | Ask to raise the limits of an account. |
| `woovi_account_limit_request_get` | Get one limit request. Returns one limit-increase request. **This is the endpoint to poll** after [creating a request](#operation/createLimitRequest). `status` stays `IN_REVIEW` until Woovi decides, and then becomes:… |
| `woovi_account_limits_get` | Get account limits. Retrieves the most recent account limits configured for a given bank account, including the stablecoin (`stableIn*` / `stableOut*`) and TED (`tedIn*` / `tedOut*` / `tedRefundReceived*` / `tedRefund… |
| `woovi_loan_list` | List your loans. Returns the loans your company originated, newest first, 20 per page. Pass `taxID` to narrow it to one borrower. |
| `woovi_loan_create` | MOVE DINHEIRO. Contrata o empréstimo de uma simulação aprovada (woovi_loan_simulate) e, depois da aprovação da Woovi, envia o Pix do valor ao tomador. Cria uma dívida com parcelas. correlationID é a chave de idempotên… |
| `woovi_loan_get` | Get a loan. State of one loan: outstanding balance, every installment with its late fee and what settles it today, repayments and the disbursement Pix. Bulk support: accepts ids for batched execution. |
| `woovi_loan_payoff_charge` | Issue a Pix charge to pay a loan. |
| `woovi_loan_simulate` | Simulate a loan. Prices a plan for a borrower: principal, term and period in, installment plan and total cost out. An `APPROVED` simulation can be contracted with `POST /api/v1/loan/operation` until `expiresAt`. A ref… |
| `woovi_billing_rule_get` | Get the billing rule. Returns the billing rule of your company: one rule per notification type, the one you saved or, while you never saved that type, the default your company was created with. Requires the `NOTIFICAT… |
| `woovi_billing_rule_update` | Change the billing rule. Changes the notifications you send and keeps everything else. Each notification changes only the fields it sends on the rule of its type: sending only `active: false` turns a notification off… |
| `woovi_partner_affiliate_list` | Get every affiliate company that is managed by you. |
| `woovi_partner_company_get` | Get an specific preregistration via taxID param. |
| `woovi_partner_company_list` | Get every preregistration that is managed by you. |
| `woovi_partner_company_create` | Create a pre registration with a partner reference (your company). |
| `woovi_payment_approve` | MOVE DINHEIRO. Pix Out, passo 2 de 2: paga o pedido criado em woovi_payment_create. Só depois do sim explícito do usuário para destino e valor. Approve a Payment Request. Endpoint to approve a payment Escopo exigido n… |
| `woovi_payment_get` | Get one Payment Escopo exigido na credencial: PAYMENT_GET. |
| `woovi_payment_list` | Get a list of payments Escopo exigido na credencial: PAYMENT_GET_LIST. |
| `woovi_payment_create` | Pix Out, passo 1 de 2: só CRIA o pedido de pagamento, nenhum dinheiro sai. |
| `woovi_pix_auth_get` | Get a Pix authentication. `id` is the Pix authentication `id` or your `correlationID`. Switch on `result`: `MATCHED` means the payer holds the declared document. On `MISMATCH` the payer's identity is never returned. E… |
| `woovi_pix_auth_create` | Create a Pix authentication for a CPF or CNPJ. |
| `woovi_pix_key_check` | Check data from a Pix key. Get data from a Pix key if it exists. **This endpoint is not enabled by default.** It queries the DICT for the holder of a Pix key that is not yours, so it has to be requested from support a… |
| `woovi_pix_key_check_external` | Check data from a Pix key. Get data from a Pix key if it exists. **This endpoint is not enabled by default.** It queries the DICT for the holder of a Pix key that is not yours, so it has to be requested from support a… |
| `woovi_pix_key_set_default` | Set a pix key as default. Set a pix key as default |
| `woovi_pix_key_delete` | Delete a Pix key. Deletes a specific Pix key, you cannot delete the default pix key |
| `woovi_pix_key_list` | Get all Pix keys. Retrieves a list of all Pix keys |
| `woovi_pix_key_create` | Create a new Pix key. Creates a new Pix key |
| `woovi_pix_key_tokens_get` | Get tokens data. Get tokens data |
| `woovi_pix_key_tokens_logs` | Get token bucket logs. Get a list of token bucket operation logs |
| `woovi_pix_key_withdraw_create` | Define a chave Pix que RECEBE os saques da conta. |
| `woovi_pix_key_withdraw_set` | Troca a chave Pix que RECEBE os saques da conta. |
| `woovi_qrcode_static_get` | Get one Pix QrCode Escopo exigido na credencial: PIX_QRCODE_GET. |
| `woovi_qrcode_static_delete` | Delete a Pix QrCode Static. Endpoint to delete a Pix QrCode Static Escopo exigido na credencial: PIX_QRCODE_DELETE. Bulk support: accepts ids for batched execution. |
| `woovi_qrcode_static_list` | Get a list of Pix QrCodes Escopo exigido na credencial: PIX_QRCODE_GET_LIST. |
| `woovi_qrcode_static_create` | Create a new Pix QrCode Static. |
| `woovi_transaction_get` | Get a Transaction Escopo exigido na credencial: TRANSACTION_GET. |
| `woovi_transaction_list` | Get a list of transactions Escopo exigido na credencial: TRANSACTION_GET_LIST. |
| `woovi_refund_get` | Get one refund Escopo exigido na credencial: REFUND_GET. |
| `woovi_refund_list` | Get a list of refunds Escopo exigido na credencial: REFUND_GET_LIST. |
| `woovi_refund_create` | MOVE DINHEIRO. Devolve um Pix recebido. correlationID é a chave de idempotência. Create a new refund. Endpoint to create a new refund for a customer Escopo exigido na credencial: REFUND_POST. |
| `woovi_transaction_refund_list` | Get the refunds of a transaction. |
| `woovi_psp_list` | Get a list of PSPs (Payment Service Providers) Escopo exigido na credencial: PSP_GET_LIST. |
| `woovi_receipt_get` | Get a PDF document related to a payment transaction formatted as a receipt by type (pix-in, pix-out, pix-refund, ted-in, ted-out or ted-refund).. |
| `woovi_stablecoin_beneficiary_wallet_qualify` | Qualify a saved beneficiary wallet. |
| `woovi_stablecoin_beneficiary_wallet_delete` | Remove a saved beneficiary wallet. |
| `woovi_stablecoin_beneficiary_wallet_enforcement` | Only allow sends to saved beneficiary wallets. |
| `woovi_stablecoin_beneficiary_wallet_list` | List your saved beneficiary wallets. |
| `woovi_stablecoin_beneficiary_wallet_create` | Save a beneficiary wallet. Saves a wallet as a cash-out destination, optionally with its BCB ACAM 212 qualification (decision tree on `StablecoinWalletQualification`; purpose codes and countries from `GET /api/v1/stab… |
| `woovi_stablecoin_deposit_approve` | MOVE DINHEIRO. Passo 2 de 2: liquida o depósito em stablecoin criado em woovi_stablecoin_deposit_create (debita o BRL da conta e entrega a stablecoin). Depois de executada, a operação não se desfaz. Approve (settle) a… |
| `woovi_stablecoin_deposit_create` | Passo 1 de 2: só CRIA o depósito em stablecoin. |
| `woovi_stablecoin_sender_wallet_qualify` | Qualify a wallet that sent crypto to your sub-account. |
| `woovi_stablecoin_sender_wallet_list` | List the wallets that sent crypto to your sub-accounts. |
| `woovi_stablecoin_limit_document_upload_url` | Get a pre-signed URL to upload a limit-increase document. |
| `woovi_stablecoin_limit_get` | Read the monthly limits of the AppID sub-account, live from the provider. |
| `woovi_stablecoin_limit_request_document_add` | Add a supporting document to a limit-increase request. |
| `woovi_stablecoin_limit_request_get` | Get a limit-increase request. Returns the request, its documents and how far the delivery to the KYB provider got (`submissionStatus`). `status` is the analysis outcome (`IN_REVIEW`, `APPROVED`, `REJECTED`) — the mont… |
| `woovi_stablecoin_limit_request_list` | List the company limit-increase requests. |
| `woovi_stablecoin_limit_request_create` | Request a higher monthly stablecoin limit. |
| `woovi_stablecoin_payout_approve` | MOVE DINHEIRO. Passo 2 de 2: vende a stablecoin do saldo e manda o BRL por Pix para a chave do payout criado em woovi_stablecoin_payout_create. Depois de executada, a operação não se desfaz. Approve a pending payout (… |
| `woovi_stablecoin_payout_get` | Get the current status of a payout. |
| `woovi_stablecoin_payout_list` | List payouts, or get one by correlationId. |
| `woovi_stablecoin_payout_create` | Passo 1 de 2: só CRIA a venda de stablecoin com envio do BRL por Pix (fica PENDING, nada sai). |
| `woovi_stablecoin_payout_quote` | Quote an INTERNAL balance off-ramp to BRL via Pix. |
| `woovi_stablecoin_purpose_request_list` | List purpose code requests. Tickets and incoming deposits the provider needs the BCB purpose of the operation for (ACAM 212, from 2026-11-01). A `TICKET` was already credited and must be regularized; a `DEPOSIT_HOLD`… |
| `woovi_stablecoin_purpose_request_answer` | Answer a purpose code request. |
| `woovi_stablecoin_qualification_options` | List the BCB purpose codes and countries for a wallet qualification. |
| `woovi_stablecoin_quote` | Get a stablecoin quote without creating a deposit. |
| `woovi_stablecoin_subaccount_balances` | Read the INTERNAL balances of a subaccount's float. |
| `woovi_stablecoin_subaccount_get` | Get a stablecoin subaccount by id. |
| `woovi_stablecoin_kyb_usd_document_upload_url` | Get a pre-signed URL to upload a KYB USD supporting document. |
| `woovi_stablecoin_kyb_usd_get` | Read the KYB USD (fiat rail) state of the company subaccount. |
| `woovi_stablecoin_kyb_usd_submit` | Submit KYB USD (fiat rail) for a confirmed stablecoin subaccount. |
| `woovi_stablecoin_subaccount_list` | List a company's stablecoin subaccounts. |
| `woovi_stablecoin_subaccount_create` | Request a new stablecoin subaccount (KYB). |
| `woovi_stablecoin_subaccount_wallets` | List the deposit addresses of a subaccount's float. |
| `woovi_stablecoin_swap_get` | Get the current status of a swap. |
| `woovi_stablecoin_swap_find` | Get the current status of a swap by correlationId. |
| `woovi_stablecoin_swap_create` | MOVE DINHEIRO. Converte uma stablecoin em outra no saldo e, com network + destinationWalletAddress, envia o resultado on-chain para essa carteira, em uma chamada só. Depois de executada, a operação não se desfaz. Envi… |
| `woovi_stablecoin_swap_quote` | Get a stablecoin swap quote without creating a swap. |
| `woovi_stablecoin_wallet_list` | Endereços on-chain para enviar USDT/USDC/BRLA ao saldo cripto da conta. |
| `woovi_statement_get` | Get statement by company. Retrieves the statement/ledger entries for a company's bank account Escopo exigido na credencial: STATEMENT_GET. |
| `woovi_subaccount_withdraw` | MOVE DINHEIRO. Saca o saldo da subconta para a chave Pix dela. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes. Withdr… |
| `woovi_subaccount_get` | Get subaccount details Escopo exigido na credencial: SUBACCOUNT_GET. |
| `woovi_subaccount_delete` | Delete a Sub Account. Deletes a Sub Account if it has no remaining balance Escopo exigido na credencial: SUBACCOUNT_DELETE. Bulk support: accepts ids for batched execution. |
| `woovi_subaccount_list` | Get a list of subaccounts Escopo exigido na credencial: SUBACCOUNT_GET_LIST. |
| `woovi_subaccount_create` | Create a subaccount Escopo exigido na credencial: SUBACCOUNT_POST. |
| `woovi_subaccount_credit` | MOVE DINHEIRO. Tira da conta principal e credita na subconta. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes. Credit… |
| `woovi_subaccount_debit` | MOVE DINHEIRO. Tira da subconta e manda para a conta principal. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes. Debit… |
| `woovi_subaccount_transfer` | MOVE DINHEIRO. Transfere entre subcontas. correlationID é a chave de idempotência. Transfer between subaccounts. Transfer between subaccounts Escopo exigido na credencial: SUBACCOUNT_TRANSFER_POST. |
| `woovi_subaccount_statement_get` | Get Sub Account statement. Returns the ledger entries (statement) for a specific subaccount. Escopo exigido na credencial: SUBACCOUNT_STATEMENT_GET. Bulk support: accepts ids for batched execution. |
| `woovi_subscription_cancel` | Cancel an Subscription Escopo exigido na credencial: SUBSCRIPTION_CANCEL_PUT. |
| `woovi_subscription_get` | Get one subscription Escopo exigido na credencial: SUBSCRIPTION_GET. |
| `woovi_subscription_list` | Get a list of subscriptions Escopo exigido na credencial: SUBSCRIPTION_GET_LIST. |
| `woovi_subscription_create` | Create a new Subscription. Endpoint to create a new Subcription Escopo exigido na credencial: SUBSCRIPTION_POST. |
| `woovi_subscription_payment_book` | Generate the payment book (carnê) of a subscription. |
| `woovi_ted_get` | Get a TED. Returns one TED of your company, incoming or outgoing, by the `correlationID` you sent it with. An incoming TED is identified by the nuop Woovi assigned it. |
| `woovi_ted_list` | Get a list of TEDs. TEDs of your company, newest first. Incoming and outgoing TEDs are in the same list; `type` tells them apart. |
| `woovi_ted_send` | MOVE DINHEIRO. Envia uma TED da conta para a conta bancária informada. Depois de executada, a operação não se desfaz. correlationID é a chave de idempotência: repita o MESMO numa nova tentativa. Send a TED. Sends a TE… |
| `woovi_ted_refund` | MOVE DINHEIRO. Devolve ao remetente, pelo valor total, uma TED recebida. Depois de executada, a operação não se desfaz. Refund a received TED. Returns a TED your company received to its sender, for the full value. The… |
| `woovi_transfer_create` | MOVE DINHEIRO. Transfere entre contas da própria empresa. correlationID é a chave de idempotência: repita o MESMO numa nova tentativa. Create a Transfer. Endpoint to to transfer values between accounts |
| `woovi_webhook_delete` | Delete a Webhook. Endpoint to delete a Webhook Escopo exigido na credencial: WEBHOOK_DELETE. Bulk support: accepts ids for batched execution. |
| `woovi_webhook_list` | Get a list of webhooks Escopo exigido na credencial: WEBHOOK_GET_LIST. |
| `woovi_webhook_create` | Create a new Webhook. Endpoint to create a new Webhook Escopo exigido na credencial: WEBHOOK_POST. |
| `woovi_webhook_event_list` | Get a list of webhook events Escopo exigido na credencial: WEBHOOK_EVENTS_GET_LIST. |
| `woovi_webhook_ips_get` | Get a list of webhook IPs Escopo exigido na credencial: WEBHOOK_IPS_GET. |
| `woovi_webhook_public_keys` | Get the public keys that verify the webhook signature. |
| `woovi_list_accounts` | Lista as contas conectadas neste MCP (id, email, label). |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: Woovi, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_woovi`.


---

## Suporte

- 📧 [woovi@mcp.ai](mailto:woovi@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/woovi-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_woovi` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
