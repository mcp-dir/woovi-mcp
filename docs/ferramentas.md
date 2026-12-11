# Ferramentas

Woovi expõe 185 ferramentas.

### 1. `woovi_account_data_check`
**Input**: `correlationID`, `pixKey` (opcional), `pixKeyType` (opcional), `holder` (opcional), `account` (opcional), `psp` (opcional)

MOVE DINHEIRO. Envia um Pix de R$ 0,01 à chave ou conta para conferir o titular; a tarifa do Pix Check é cobrada mesmo se o destino recusar. Check a Pix key or a bank account with a R$ 0,01 Pix. Checks that a Pix key…

### 2. `woovi_account_get`
**Input**: `accountId`, `account` (opcional)

Get an Account Escopo exigido na credencial: ACCOUNT_GET.

### 3. `woovi_account_close`
**Input**: `accountId`, `account` (opcional)

ENCERRA a conta. Só com pedido explícito do usuário. Close an Account. Closes an Account. Notes: - Accounts with balance cannot be closed. Escopo exigido na credencial: ACCOUNT_DELETE.

### 4. `woovi_account_list`
**Input**: `email` (opcional), `skip` (opcional), `limit` (opcional), `account` (opcional)

Get a list of Accounts Escopo exigido na credencial: ACCOUNT_GET_LIST.

### 5. `woovi_account_duplicate`
**Input**: `account` (opcional)

Duplicates the Account. Duplicates the account associated with the authorization appId. Requires the bank account feature to be enabled. Escopo exigido na credencial: ACCOUNT_POST.

### 6. `woovi_account_register_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get account register by CorrelationID.

### 7. `woovi_account_register_delete`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Delete an account registration.

### 8. `woovi_account_withdraw`
**Input**: `accountId`, `value`, `account` (opcional)

MOVE DINHEIRO. Saca o valor da conta para a conta bancária cadastrada. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes…

### 9. `woovi_anticipation_approve`
**Input**: `id`, `account` (opcional), `ids` (opcional)

MOVE DINHEIRO. Aprova o pedido de antecipação e dispara o Pix ao beneficiário. Depois de executada, a operação não se desfaz. Approve an anticipation request. Approves a PENDING request and triggers the Pix Out to the…

### 10. `woovi_anticipation_balance_sync`
**Input**: `items`, `account` (opcional)

Bulk-sync beneficiary balances.

### 11. `woovi_anticipation_beneficiary_activate`
**Input**: `taxID`, `account` (opcional)

Activate a beneficiary. Reactivates a beneficiary previously deactivated.

### 12. `woovi_anticipation_beneficiary_deactivate`
**Input**: `taxID`, `account` (opcional)

Deactivate a beneficiary. Deactivates a beneficiary; blocks new anticipations and app login.

### 13. `woovi_anticipation_beneficiary_create`
**Input**: `return_existing` (opcional), `name`, `taxID`, `cpf` (opcional), `notifyEmail` (opcional), `notifyPhone` (opcional), `availableAmount` (opcional), `maxAdvanceableAmount` (opcional), `feeDestinationAccountId` (opcional), `paymentDaysOverride` (opcional), `frequencyOverride` (opcional), `correlationID` (opcional), `account` (opcional)

Register a beneficiary. Registers a beneficiary bound to the company resolved from the app_id. Idempotent on the payout key: send `?return_existing=true` to get the existing beneficiary (200) instead of a 409.

### 14. `woovi_anticipation_list`
**Input**: `status` (opcional), `limit` (opcional), `account` (opcional)

List anticipation requests. Lists the company's anticipation requests. Poll `?status=PENDING` to discover requests awaiting your approval before settlement. Requires the `anticipation.request.read` scope. Escopo exigi…

### 15. `woovi_anticipation_reject`
**Input**: `id`, `reason` (opcional), `account` (opcional), `ids` (opcional)

Reject an anticipation request.

### 16. `woovi_application_scopes_list`
**Input**: `code` (opcional), `account` (opcional)

List the API scope groups an application can request.

### 17. `woovi_boleto_transaction_list`
**Input**: `type` (opcional), `status` (opcional), `start` (opcional), `end` (opcional), `settledStart` (opcional), `settledEnd` (opcional), `skip` (opcional), `limit` (opcional), `account` (opcional)

List boleto transactions. Lists the boleto transactions of your company, most recent first, so you can reconcile boleto receivables and payments against your own records. A transaction is either a `BOLETO_IN` — a bole…

### 18. `woovi_boleto_transaction_get`
**Input**: `boletoTransactionID`, `account` (opcional)

Get a boleto transaction. Returns one boleto transaction of your company. The id is the `boletoTransactionID` delivered in the `BOLETO_SETTLED` webhook, so you can confirm a settlement you were notified about. Require…

### 19. `woovi_boleto_validate`
**Input**: `barcode`, `account` (opcional)

Validate a boleto by barcode. Validates a boleto by its barcode before paying it. This is step 1 of the Boleto OUT flow: it confirms the amount, due date and beneficiary so you can review the boleto before creating th…

### 20. `woovi_charge_card_checkout_create`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Create the credit card checkout of a charge.

### 21. `woovi_cashback_balance_get`
**Input**: `taxID`, `account` (opcional)

Get the exclusive cashback amount an user still has to receive by taxID.

### 22. `woovi_cashback_create`
**Input**: `taxID` (opcional), `value` (opcional), `account` (opcional)

MOVE DINHEIRO. Concede cashback a um cliente. Get or create cashback for a customer.. Create a new cashback exclusive for the customer with a given taxID. If the customer already has a pending excluisve cashback, this…

### 23. `woovi_charge_qrcode_image`
**Input**: `id`, `size` (opcional), `account` (opcional), `ids` (opcional)

Get an image of Qr Code from a Charge Escopo exigido na credencial: CHARGE_IMAGE_GET.

### 24. `woovi_charge_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one charge Escopo exigido na credencial: CHARGE_GET.

### 25. `woovi_charge_update_expiration`
**Input**: `id`, `expiresDate` (opcional), `account` (opcional), `ids` (opcional)

Edit expiration date of a charge Escopo exigido na credencial: CHARGE_PATCH.

### 26. `woovi_charge_delete`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Delete a charge Escopo exigido na credencial: CHARGE_DELETE.

### 27. `woovi_charge_list`
**Input**: `start` (opcional), `end` (opcional), `status` (opcional), `customer` (opcional), `subscription` (opcional), `account` (opcional)

Get a list of charges Escopo exigido na credencial: CHARGE_GET_LIST.

### 28. `woovi_charge_create`
**Input**: `return_existing` (opcional), `correlationID`, `value`, `type` (opcional), `cardInstallments` (opcional), `comment` (opcional), `expiresIn` (opcional), `expiresDate` (opcional), `dueDate` (opcional), `customer` (opcional), `ensureSameTaxID` (opcional), `fixedLocation` (opcional), `paymentLinkID` (opcional), `daysForDueDate` (opcional), `daysAfterDueDate` (opcional), `interests` (opcional), `fines` (opcional), `discountSettings` (opcional), `additionalInfo` (opcional), `enableCashbackPercentage` (opcional), `enableCashbackExclusivePercentage` (opcional), `subaccount` (opcional), `pixKey` (opcional), `splits` (opcional), `account` (opcional)

Create a new Charge. Endpoint to create a new Charge for a customer. ## Split You can split the value of a charge across other accounts by sending the `splits` array in the request body. Each item accepts: - `value`:…

### 29. `woovi_charge_refund_list`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get all refunds of a charge. Endpoint to get all refunds of a charge Escopo exigido na credencial: CHARGE_REFUND_GET_LIST. Bulk support: accepts ids for batched execution.

### 30. `woovi_charge_refund_create`
**Input**: `id`, `correlationID`, `value` (opcional), `comment` (opcional), `account` (opcional), `ids` (opcional)

MOVE DINHEIRO. Devolve ao pagador o valor (total ou parcial) de uma cobrança paga. correlationID é a chave de idempotência. Create a new refund for a charge. Endpoint to create a new refund for a charge Escopo exigido…

### 31. `woovi_company_get`
**Input**: `account` (opcional)

Get a Company Escopo exigido na credencial: COMPANY_GET.

### 32. `woovi_customer_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one customer Escopo exigido na credencial: CUSTOMER_GET.

### 33. `woovi_customer_update`
**Input**: `id`, `name` (opcional), `email` (opcional), `phone` (opcional), `taxID` (opcional), `address` (opcional), `account` (opcional), `ids` (opcional)

Update a Customer. Endpoint to update a Customer Escopo exigido na credencial: CUSTOMER_PATCH. Bulk support: accepts ids for batched execution.

### 34. `woovi_customer_list`
**Input**: `account` (opcional)

Get a list of customers Escopo exigido na credencial: CUSTOMER_GET_LIST.

### 35. `woovi_customer_create`
**Input**: `name`, `email` (opcional), `phone` (opcional), `taxID` (opcional), `correlationID` (opcional), `address` (opcional), `account` (opcional)

Create a new Customer. Endpoint to create a new Customer Escopo exigido na credencial: CUSTOMER_POST.

### 36. `woovi_emv_decode`
**Input**: `emv`, `account` (opcional)

Parse EMV (PIX) QR code and optionally resolve COB/REC locations Escopo exigido na credencial: DECODE_EMV_POST.

### 37. `woovi_dispute_evidence_add`
**Input**: `id`, `documents` (opcional), `account` (opcional), `ids` (opcional)

Upload new evidence. Upload evidence files for a dispute (MED). [How to get the dispute id](https://developers.woovi.com/docs/disputa/how-add-new-evidence-in-dispute#1-obter-o-id-da-disputa) Escopo exigido na credenci…

### 38. `woovi_dispute_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one dispute Escopo exigido na credencial: DISPUTE_GET.

### 39. `woovi_dispute_list`
**Input**: `start` (opcional), `end` (opcional), `account` (opcional)

Get a list of disputes Escopo exigido na credencial: DISPUTE_GET_LIST.

### 40. `woovi_funds_recovery_cancel`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Cancel a funds recovery (MED).

### 41. `woovi_funds_recovery_disputes`
**Input**: `id`, `account` (opcional), `ids` (opcional)

List the disputes related to a funds recovery (MED).

### 42. `woovi_funds_recovery_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one funds recovery (MED). Endpoint to get a funds recovery (MED). Use it to follow the progress of the funds recovery through the `status` and `events` fields. Escopo exigido na credencial: FUNDS_RECOVERY_GET. Bul…

### 43. `woovi_funds_recovery_infraction_reports`
**Input**: `id`, `account` (opcional), `ids` (opcional)

List the infraction reports of a funds recovery (MED).

### 44. `woovi_funds_recovery_create`
**Input**: `transactionEndToEndId`, `situationType`, `details`, `account` (opcional)

MOVE DINHEIRO. Abre um pedido de devolução (MED) de um Pix enviado. Open a funds recovery (MED). Endpoint to open a funds recovery (MED) for a Pix transaction sent from your account. Only one funds recovery can be ope…

### 45. `woovi_funds_recovery_refund_solicitations`
**Input**: `id`, `account` (opcional), `ids` (opcional)

List the refund solicitations of a funds recovery (MED).

### 46. `woovi_installment_charge`
**Input**: `id`, `value` (opcional), `account` (opcional), `ids` (opcional)

Cobra uma parcela do cliente pelo Pix Automático.

### 47. `woovi_installment_charge_retry`
**Input**: `id`, `value` (opcional), `account` (opcional), `ids` (opcional)

Tenta de novo cobrar uma parcela do cliente pelo Pix Automático.

### 48. `woovi_installment_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one installment Escopo exigido na credencial: SUBSCRIPTION_INSTALLMENT_GET.

### 49. `woovi_installment_list`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get a list of installments by subscription Escopo exigido na credencial: SUBSCRIPTION_INSTALLMENT_GET_LIST.

### 50. `woovi_invoice_cancel`
**Input**: `correlationID`, `account` (opcional)

Cancel an invoice

### 51. `woovi_invoice_list`
**Input**: `start` (opcional), `end` (opcional), `skip` (opcional), `limit` (opcional), `account` (opcional)

Get invoices

### 52. `woovi_invoice_create`
**Input**: `description` (opcional), `billingDate` (opcional), `correlationID` (opcional), `charge` (opcional), `value` (opcional), `customerId` (opcional), `customer` (opcional), `account` (opcional)

Create a new invoice

### 53. `woovi_invoice_integration_get`
**Input**: `account` (opcional)

Get the invoice integration status and config for the authenticated company

### 54. `woovi_invoice_integration_create`
**Input**: `cityServiceCode` (opcional), `municipalSubscription` (opcional), `rpsNumber` (opcional), `specialTax` (opcional), `taxRegime` (opcional), `federalTaxDetermination` (opcional), `municipalTaxDetermination` (opcional), `isPortalNacional` (opcional), `isActive` (opcional), `account` (opcional)

Create or upsert the invoice integration for the authenticated company.

### 55. `woovi_invoice_integration_update`
**Input**: `cityServiceCode` (opcional), `municipalSubscription` (opcional), `rpsNumber` (opcional), `specialTax` (opcional), `taxRegime` (opcional), `legalNature` (opcional), `federalTaxDetermination` (opcional), `municipalTaxDetermination` (opcional), `isPortalNacional` (opcional), `account` (opcional)

Update the tax fields of the invoice integration.

### 56. `woovi_invoice_integration_toggle`
**Input**: `isActive`, `account` (opcional)

Activate or deactivate the invoice integration for the authenticated company

### 57. `woovi_invoice_integration_test`
**Input**: `account` (opcional)

Issue a test invoice for the invoice integration.

### 58. `woovi_invoice_pdf`
**Input**: `correlationID`, `account` (opcional)

Get invoice PDF document

### 59. `woovi_invoice_xml`
**Input**: `correlationID`, `account` (opcional)

Get invoice XML document

### 60. `woovi_kyc_bc_protection_get`
**Input**: `correlationID`, `account` (opcional)

Read the BC Protege+ gate of an account register.

### 61. `woovi_kyc_bc_protection_resend`
**Input**: `correlationID`, `taxID`, `account` (opcional)

Re-run the BC Protege+ verification for one tax ID.

### 62. `woovi_kyc_documents_list`
**Input**: `correlationID`, `account` (opcional)

List the company documents of an account register.

### 63. `woovi_kyc_documents_add`
**Input**: `correlationID`, `documents`, `account` (opcional)

Attach company documents to an account register.

### 64. `woovi_kyc_pix_authentication_get`
**Input**: `pixAuthenticationId`, `account` (opcional)

Read the result of a Pix authentication ceremony.

### 65. `woovi_kyc_pix_authentication_create`
**Input**: `correlationID`, `representativeId`, `account` (opcional)

Create a Pix authentication ceremony for a representative.

### 66. `woovi_kyc_onboarding_create`
**Input**: `taxID`, `taxIDType` (opcional), `partner` (opcional), `internationalAccount` (opcional), `correlationID` (opcional), `website` (opcional), `businessDescription` (opcional), `redirectUrl` (opcional), `representatives` (opcional), `company` (opcional), `user` (opcional), `account` (opcional)

Create a KYC onboarding. Creates a new KYC onboarding for a merchant. Returns a link that should be sent to the merchant so they can fill in their registration data. The register starts in `PENDING`, with the represen…

### 67. `woovi_kyc_representative_documents_add`
**Input**: `correlationID`, `representativeId`, `documents`, `account` (opcional)

Attach identity and selfie files to a representative.

### 68. `woovi_kyc_email_code_send`
**Input**: `correlationID`, `representativeId`, `account` (opcional)

Send the email code to a ceremony admin.

### 69. `woovi_kyc_email_code_verify`
**Input**: `correlationID`, `representativeId`, `code`, `account` (opcional)

Confirm the email code a ceremony admin received.

### 70. `woovi_kyc_phone_code_send`
**Input**: `correlationID`, `representativeId`, `account` (opcional)

Send the WhatsApp phone code to a ceremony admin.

### 71. `woovi_kyc_phone_code_verify`
**Input**: `correlationID`, `representativeId`, `code`, `account` (opcional)

Confirm the WhatsApp phone code a ceremony admin received.

### 72. `woovi_kyc_representatives_list`
**Input**: `correlationID`, `account` (opcional)

List the representatives of an account register.

### 73. `woovi_kyc_representative_create`
**Input**: `correlationID`, `name`, `taxID`, `type` (opcional), `birthDate` (opcional), `email` (opcional), `phone` (opcional), `motherName` (opcional), `address` (opcional), `documents` (opcional), `account` (opcional)

Add a representative, optionally with its documents.

### 74. `woovi_kyc_rfi_get`
**Input**: `correlationID`, `account` (opcional)

Read the request for information of an account register.

### 75. `woovi_kyc_rfi_answer`
**Input**: `correlationID`, `documents` (opcional), `representatives` (opcional), `account` (opcional)

Answer the file items of an open request for information.

### 76. `woovi_kyc_onboarding_submit`
**Input**: `correlationID`, `account` (opcional)

Submit an account register for compliance review.

### 77. `woovi_kyc_validation_get`
**Input**: `correlationID`, `account` (opcional)

Get a KYC validation by correlationID.

### 78. `woovi_kyc_validation_create`
**Input**: `taxId`, `correlationID`, `account` (opcional)

Create a KYC validation for a Tax ID.

### 79. `woovi_account_limit_request_list`
**Input**: `limit` (opcional), `skip` (opcional), `account` (opcional)

List your limit requests. Returns the limit-increase requests of your company, newest first. Escopo exigido na credencial: ACCOUNT_LIMITS_GET.

### 80. `woovi_account_limit_request_create`
**Input**: `companyBankAccountId`, `documents`, `description` (opcional), `limitRequestReason` (opcional), `pixDayLimit`, `pixNightLimit`, `pixOutSameHolderDayLimit` (opcional), `pixOutSameHolderNightLimit` (opcional), `pixOutDifferentHolderDayLimit` (opcional), `pixOutDifferentHolderNightLimit` (opcional), `pixInSameHolderDayLimit` (opcional), `pixInSameHolderNightLimit` (opcional), `pixInDifferentHolderDayLimit` (opcional), `pixInDifferentHolderNightLimit` (opcional), `account` (opcional)

Ask to raise the limits of an account.

### 81. `woovi_account_limit_request_get`
**Input**: `limitRequestId`, `account` (opcional)

Get one limit request. Returns one limit-increase request. **This is the endpoint to poll** after [creating a request](#operation/createLimitRequest). `status` stays `IN_REVIEW` until Woovi decides, and then becomes:…

### 82. `woovi_account_limits_get`
**Input**: `accountId`, `account` (opcional)

Get account limits. Retrieves the most recent account limits configured for a given bank account, including the stablecoin (`stableIn*` / `stableOut*`) and TED (`tedIn*` / `tedOut*` / `tedRefundReceived*` / `tedRefund…

### 83. `woovi_loan_list`
**Input**: `taxID` (opcional), `status` (opcional), `date` (opcional), `skip` (opcional), `limit` (opcional), `account` (opcional)

List your loans. Returns the loans your company originated, newest first, 20 per page. Pass `taxID` to narrow it to one borrower.

### 84. `woovi_loan_create`
**Input**: `simulationId`, `pixKey` (opcional), `correlationID`, `account` (opcional)

MOVE DINHEIRO. Contrata o empréstimo de uma simulação aprovada (woovi_loan_simulate) e, depois da aprovação da Woovi, envia o Pix do valor ao tomador. Cria uma dívida com parcelas. correlationID é a chave de idempotên…

### 85. `woovi_loan_get`
**Input**: `id`, `date` (opcional), `account` (opcional), `ids` (opcional)

Get a loan. State of one loan: outstanding balance, every installment with its late fee and what settles it today, repayments and the disbursement Pix. Bulk support: accepts ids for batched execution.

### 86. `woovi_loan_payoff_charge`
**Input**: `id`, `scope`, `seqs` (opcional), `amount` (opcional), `extras` (opcional), `customer` (opcional), `date` (opcional), `account` (opcional), `ids` (opcional)

Issue a Pix charge to pay a loan.

### 87. `woovi_loan_simulate`
**Input**: `taxID`, `amount`, `installmentNumber`, `period` (opcional), `correlationID` (opcional), `account` (opcional)

Simulate a loan. Prices a plan for a borrower: principal, term and period in, installment plan and total cost out. An `APPROVED` simulation can be contracted with `POST /api/v1/loan/operation` until `expiresAt`. A ref…

### 88. `woovi_billing_rule_get`
**Input**: `account` (opcional)

Get the billing rule. Returns the billing rule of your company: one rule per notification type, the one you saved or, while you never saved that type, the default your company was created with. Requires the `NOTIFICAT…

### 89. `woovi_billing_rule_update`
**Input**: `notifications`, `account` (opcional)

Change the billing rule. Changes the notifications you send and keeps everything else. Each notification changes only the fields it sends on the rule of its type: sending only `active: false` turns a notification off…

### 90. `woovi_partner_affiliate_list`
**Input**: `account` (opcional)

Get every affiliate company that is managed by you.

### 91. `woovi_partner_company_get`
**Input**: `taxID`, `account` (opcional)

Get an specific preregistration via taxID param.

### 92. `woovi_partner_company_list`
**Input**: `account` (opcional)

Get every preregistration that is managed by you.

### 93. `woovi_partner_company_create`
**Input**: `preRegistration` (opcional), `user` (opcional), `account` (opcional)

Create a pre registration with a partner reference (your company).

### 94. `woovi_payment_approve`
**Input**: `correlationID`, `account` (opcional)

MOVE DINHEIRO. Pix Out, passo 2 de 2: paga o pedido criado em woovi_payment_create. Só depois do sim explícito do usuário para destino e valor. Approve a Payment Request. Endpoint to approve a payment Escopo exigido n…

### 95. `woovi_payment_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one Payment Escopo exigido na credencial: PAYMENT_GET.

### 96. `woovi_payment_list`
**Input**: `account` (opcional)

Get a list of payments Escopo exigido na credencial: PAYMENT_GET_LIST.

### 97. `woovi_payment_create`
**Input**: `type`, `value` (opcional), `destinationAlias` (opcional), `destinationAliasType` (opcional), `correlationID`, `pixKeyEndToEndId` (opcional), `comment` (opcional), `metadata` (opcional), `qrCode` (opcional), `sourceAccountId` (opcional), `psp` (opcional), `holder` (opcional), `account` (opcional), `boletoBarcode` (opcional)

Pix Out, passo 1 de 2: só CRIA o pedido de pagamento, nenhum dinheiro sai.

### 98. `woovi_pix_auth_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get a Pix authentication. `id` is the Pix authentication `id` or your `correlationID`. Switch on `result`: `MATCHED` means the payer holds the declared document. On `MISMATCH` the payer's identity is never returned. E…

### 99. `woovi_pix_auth_create`
**Input**: `correlationID`, `taxID`, `name` (opcional), `expiresIn` (opcional), `returnUrl` (opcional), `account` (opcional)

Create a Pix authentication for a CPF or CNPJ.

### 100. `woovi_pix_key_check`
**Input**: `pixKey`, `account` (opcional)

Check data from a Pix key. Get data from a Pix key if it exists. **This endpoint is not enabled by default.** It queries the DICT for the holder of a Pix key that is not yours, so it has to be requested from support a…

### 101. `woovi_pix_key_check_external`
**Input**: `pixKey`, `account` (opcional)

Check data from a Pix key. Get data from a Pix key if it exists. **This endpoint is not enabled by default.** It queries the DICT for the holder of a Pix key that is not yours, so it has to be requested from support a…

### 102. `woovi_pix_key_set_default`
**Input**: `pixKey`, `account` (opcional)

Set a pix key as default. Set a pix key as default

### 103. `woovi_pix_key_delete`
**Input**: `pixKey`, `account` (opcional)

Delete a Pix key. Deletes a specific Pix key, you cannot delete the default pix key

### 104. `woovi_pix_key_list`
**Input**: `skip` (opcional), `limit` (opcional), `account` (opcional)

Get all Pix keys. Retrieves a list of all Pix keys

### 105. `woovi_pix_key_create`
**Input**: `key`, `type`, `account` (opcional)

Create a new Pix key. Creates a new Pix key

### 106. `woovi_pix_key_tokens_get`
**Input**: `account` (opcional)

Get tokens data. Get tokens data

### 107. `woovi_pix_key_tokens_logs`
**Input**: `skip` (opcional), `limit` (opcional), `companyBankAccount` (opcional), `account` (opcional)

Get token bucket logs. Get a list of token bucket operation logs

### 108. `woovi_pix_key_withdraw_create`
**Input**: `pixKey`, `pixKeyType` (opcional), `account` (opcional)

Define a chave Pix que RECEBE os saques da conta.

### 109. `woovi_pix_key_withdraw_set`
**Input**: `pixKey`, `pixKeyType` (opcional), `account` (opcional)

Troca a chave Pix que RECEBE os saques da conta.

### 110. `woovi_qrcode_static_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one Pix QrCode Escopo exigido na credencial: PIX_QRCODE_GET.

### 111. `woovi_qrcode_static_delete`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Delete a Pix QrCode Static. Endpoint to delete a Pix QrCode Static Escopo exigido na credencial: PIX_QRCODE_DELETE. Bulk support: accepts ids for batched execution.

### 112. `woovi_qrcode_static_list`
**Input**: `account` (opcional)

Get a list of Pix QrCodes Escopo exigido na credencial: PIX_QRCODE_GET_LIST.

### 113. `woovi_qrcode_static_create`
**Input**: `name`, `correlationID` (opcional), `value` (opcional), `comment` (opcional), `pixKey` (opcional), `account` (opcional)

Create a new Pix QrCode Static.

### 114. `woovi_transaction_get`
**Input**: `id`, `companyBankAccount` (opcional), `account` (opcional), `ids` (opcional)

Get a Transaction Escopo exigido na credencial: TRANSACTION_GET.

### 115. `woovi_transaction_list`
**Input**: `start` (opcional), `end` (opcional), `charge` (opcional), `pixQrCode` (opcional), `withdrawal` (opcional), `hasWebhook` (opcional), `type` (opcional), `account` (opcional)

Get a list of transactions Escopo exigido na credencial: TRANSACTION_GET_LIST.

### 116. `woovi_refund_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one refund Escopo exigido na credencial: REFUND_GET.

### 117. `woovi_refund_list`
**Input**: `account` (opcional)

Get a list of refunds Escopo exigido na credencial: REFUND_GET_LIST.

### 118. `woovi_refund_create`
**Input**: `value`, `transactionEndToEndId`, `correlationID`, `comment` (opcional), `account` (opcional)

MOVE DINHEIRO. Devolve um Pix recebido. correlationID é a chave de idempotência. Create a new refund. Endpoint to create a new refund for a customer Escopo exigido na credencial: REFUND_POST.

### 119. `woovi_transaction_refund_list`
**Input**: `endToEndId`, `account` (opcional)

Get the refunds of a transaction.

### 120. `woovi_psp_list`
**Input**: `ispb` (opcional), `name` (opcional), `compe` (opcional), `account` (opcional)

Get a list of PSPs (Payment Service Providers) Escopo exigido na credencial: PSP_GET_LIST.

### 121. `woovi_receipt_get`
**Input**: `ReceiptType`, `ID`, `account` (opcional)

Get a PDF document related to a payment transaction formatted as a receipt by type (pix-in, pix-out, pix-refund, ted-in, ted-out or ted-refund)..

### 122. `woovi_stablecoin_beneficiary_wallet_qualify`
**Input**: `id`, `subAccountId` (opcional), `isSelfCustody`, `beneficiaryName`, `beneficiaryCountry` (opcional), `custodianName` (opcional), `purposeCode` (opcional), `account` (opcional), `ids` (opcional)

Qualify a saved beneficiary wallet.

### 123. `woovi_stablecoin_beneficiary_wallet_delete`
**Input**: `id`, `subAccountId` (opcional), `account` (opcional), `ids` (opcional)

Remove a saved beneficiary wallet.

### 124. `woovi_stablecoin_beneficiary_wallet_enforcement`
**Input**: `subAccountId` (opcional), `enforce`, `account` (opcional)

Only allow sends to saved beneficiary wallets.

### 125. `woovi_stablecoin_beneficiary_wallet_list`
**Input**: `subAccountId` (opcional), `network` (opcional), `qualificationStatus` (opcional), `account` (opcional)

List your saved beneficiary wallets.

### 126. `woovi_stablecoin_beneficiary_wallet_create`
**Input**: `subAccountId` (opcional), `network`, `address`, `label` (opcional), `qualification` (opcional), `account` (opcional)

Save a beneficiary wallet. Saves a wallet as a cash-out destination, optionally with its BCB ACAM 212 qualification (decision tree on `StablecoinWalletQualification`; purpose codes and countries from `GET /api/v1/stab…

### 127. `woovi_stablecoin_deposit_approve`
**Input**: `correlationId`, `account` (opcional)

MOVE DINHEIRO. Passo 2 de 2: liquida o depósito em stablecoin criado em woovi_stablecoin_deposit_create (debita o BRL da conta e entrega a stablecoin). Depois de executada, a operação não se desfaz. Approve (settle) a…

### 128. `woovi_stablecoin_deposit_create`
**Input**: `inputCurrency` (opcional), `inputPaymentMethod` (opcional), `value` (opcional), `grossAmount` (opcional), `currency`, `network` (opcional), `subAccountId` (opcional), `correlationId`, `destinationWalletAddress` (opcional), `destinationWalletQualification` (opcional), `purposeCode` (opcional), `account` (opcional)

Passo 1 de 2: só CRIA o depósito em stablecoin.

### 129. `woovi_stablecoin_sender_wallet_qualify`
**Input**: `id`, `isSelfCustody`, `beneficiaryName`, `beneficiaryCountry` (opcional), `custodianName` (opcional), `purposeCode` (opcional), `account` (opcional), `ids` (opcional)

Qualify a wallet that sent crypto to your sub-account.

### 130. `woovi_stablecoin_sender_wallet_list`
**Input**: `qualificationStatus` (opcional), `subAccountId` (opcional), `limit` (opcional), `cursor` (opcional), `account` (opcional)

List the wallets that sent crypto to your sub-accounts.

### 131. `woovi_stablecoin_limit_document_upload_url`
**Input**: `type`, `fileName`, `mimeType`, `account` (opcional)

Get a pre-signed URL to upload a limit-increase document.

### 132. `woovi_stablecoin_limit_get`
**Input**: `subAccountId` (opcional), `account` (opcional)

Read the monthly limits of the AppID sub-account, live from the provider.

### 133. `woovi_stablecoin_limit_request_document_add`
**Input**: `limitRequestId`, `type`, `bucketName`, `path`, `fileName` (opcional), `mimeType` (opcional), `account` (opcional)

Add a supporting document to a limit-increase request.

### 134. `woovi_stablecoin_limit_request_get`
**Input**: `limitRequestId`, `account` (opcional)

Get a limit-increase request. Returns the request, its documents and how far the delivery to the KYB provider got (`submissionStatus`). `status` is the analysis outcome (`IN_REVIEW`, `APPROVED`, `REJECTED`) — the mont…

### 135. `woovi_stablecoin_limit_request_list`
**Input**: `account` (opcional)

List the company limit-increase requests.

### 136. `woovi_stablecoin_limit_request_create`
**Input**: `desiredMonthlyLimit`, `description` (opcional), `documents`, `account` (opcional)

Request a higher monthly stablecoin limit.

### 137. `woovi_stablecoin_payout_approve`
**Input**: `correlationId`, `account` (opcional)

MOVE DINHEIRO. Passo 2 de 2: vende a stablecoin do saldo e manda o BRL por Pix para a chave do payout criado em woovi_stablecoin_payout_create. Depois de executada, a operação não se desfaz. Approve a pending payout (…

### 138. `woovi_stablecoin_payout_get`
**Input**: `payoutId`, `account` (opcional)

Get the current status of a payout.

### 139. `woovi_stablecoin_payout_list`
**Input**: `correlationId` (opcional), `status` (opcional), `isRefunded` (opcional), `start` (opcional), `end` (opcional), `skip` (opcional), `limit` (opcional), `account` (opcional)

List payouts, or get one by correlationId.

### 140. `woovi_stablecoin_payout_create`
**Input**: `value`, `currency`, `pixKey`, `pixKeyType` (opcional), `correlationId`, `pixMessage` (opcional), `account` (opcional)

Passo 1 de 2: só CRIA a venda de stablecoin com envio do BRL por Pix (fica PENDING, nada sai).

### 141. `woovi_stablecoin_payout_quote`
**Input**: `value`, `currency`, `account` (opcional)

Quote an INTERNAL balance off-ramp to BRL via Pix.

### 142. `woovi_stablecoin_purpose_request_list`
**Input**: `status` (opcional), `limit` (opcional), `cursor` (opcional), `account` (opcional)

List purpose code requests. Tickets and incoming deposits the provider needs the BCB purpose of the operation for (ACAM 212, from 2026-11-01). A `TICKET` was already credited and must be regularized; a `DEPOSIT_HOLD`…

### 143. `woovi_stablecoin_purpose_request_answer`
**Input**: `id`, `purposeCode`, `account` (opcional), `ids` (opcional)

Answer a purpose code request.

### 144. `woovi_stablecoin_qualification_options`
**Input**: `account` (opcional)

List the BCB purpose codes and countries for a wallet qualification.

### 145. `woovi_stablecoin_quote`
**Input**: `inputCurrency` (opcional), `inputPaymentMethod` (opcional), `subAccountId` (opcional), `purposeCode` (opcional), `network` (opcional), `value` (opcional), `grossAmount` (opcional), `currency` (opcional), `account` (opcional)

Get a stablecoin quote without creating a deposit.

### 146. `woovi_stablecoin_subaccount_balances`
**Input**: `subAccountId`, `account` (opcional)

Read the INTERNAL balances of a subaccount's float.

### 147. `woovi_stablecoin_subaccount_get`
**Input**: `subAccountId`, `account` (opcional)

Get a stablecoin subaccount by id.

### 148. `woovi_stablecoin_kyb_usd_document_upload_url`
**Input**: `type`, `fileName`, `mimeType`, `account` (opcional)

Get a pre-signed URL to upload a KYB USD supporting document.

### 149. `woovi_stablecoin_kyb_usd_get`
**Input**: `account` (opcional)

Read the KYB USD (fiat rail) state of the company subaccount.

### 150. `woovi_stablecoin_kyb_usd_submit`
**Input**: `subAccountId`, `businessType`, `businessIndustries`, `website` (opcional), `proofOfRevenue` (opcional), `proofOfFinancialCapacity` (opcional), `proofOfAddressCompany` (opcional), `proofOfRevenueUrl` (opcional), `proofOfFinancialCapacityUrl` (opcional), `proofOfAddressCompanyUrl` (opcional), `account` (opcional)

Submit KYB USD (fiat rail) for a confirmed stablecoin subaccount.

### 151. `woovi_stablecoin_subaccount_list`
**Input**: `account` (opcional)

List a company's stablecoin subaccounts.

### 152. `woovi_stablecoin_subaccount_create`
**Input**: `accountRegisterId` (opcional), `companyBankAccountId` (opcional), `account` (opcional)

Request a new stablecoin subaccount (KYB).

### 153. `woovi_stablecoin_subaccount_wallets`
**Input**: `subAccountId`, `account` (opcional)

List the deposit addresses of a subaccount's float.

### 154. `woovi_stablecoin_swap_get`
**Input**: `swapId`, `account` (opcional)

Get the current status of a swap.

### 155. `woovi_stablecoin_swap_find`
**Input**: `correlationId`, `account` (opcional)

Get the current status of a swap by correlationId.

### 156. `woovi_stablecoin_swap_create`
**Input**: `value`, `from`, `to`, `network` (opcional), `destinationWalletAddress` (opcional), `destinationWalletQualification` (opcional), `subAccountId` (opcional), `correlationId`, `account` (opcional)

MOVE DINHEIRO. Converte uma stablecoin em outra no saldo e, com network + destinationWalletAddress, envia o resultado on-chain para essa carteira, em uma chamada só. Depois de executada, a operação não se desfaz. Envi…

### 157. `woovi_stablecoin_swap_quote`
**Input**: `value`, `from`, `to`, `network` (opcional), `account` (opcional)

Get a stablecoin swap quote without creating a swap.

### 158. `woovi_stablecoin_wallet_list`
**Input**: `account` (opcional)

Endereços on-chain para enviar USDT/USDC/BRLA ao saldo cripto da conta.

### 159. `woovi_statement_get`
**Input**: `start` (opcional), `end` (opcional), `skip` (opcional), `limit` (opcional), `companyBankAccount` (opcional), `account` (opcional)

Get statement by company. Retrieves the statement/ledger entries for a company's bank account Escopo exigido na credencial: STATEMENT_GET.

### 160. `woovi_subaccount_withdraw`
**Input**: `id`, `value` (opcional), `account` (opcional), `ids` (opcional)

MOVE DINHEIRO. Saca o saldo da subconta para a chave Pix dela. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes. Withdr…

### 161. `woovi_subaccount_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get subaccount details Escopo exigido na credencial: SUBACCOUNT_GET.

### 162. `woovi_subaccount_delete`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Delete a Sub Account. Deletes a Sub Account if it has no remaining balance Escopo exigido na credencial: SUBACCOUNT_DELETE. Bulk support: accepts ids for batched execution.

### 163. `woovi_subaccount_list`
**Input**: `account` (opcional)

Get a list of subaccounts Escopo exigido na credencial: SUBACCOUNT_GET_LIST.

### 164. `woovi_subaccount_create`
**Input**: `pixKey` (opcional), `pixKeyType` (opcional), `name` (opcional), `account` (opcional)

Create a subaccount Escopo exigido na credencial: SUBACCOUNT_POST.

### 165. `woovi_subaccount_credit`
**Input**: `id`, `value`, `description` (opcional), `account` (opcional), `ids` (opcional)

MOVE DINHEIRO. Tira da conta principal e credita na subconta. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes. Credit…

### 166. `woovi_subaccount_debit`
**Input**: `id`, `value`, `description` (opcional), `account` (opcional), `ids` (opcional)

MOVE DINHEIRO. Tira da subconta e manda para a conta principal. A Woovi não aceita chave de idempotência aqui: se a chamada der erro de rede ou demorar, NÃO repita; confira o extrato (woovi_statement_get) antes. Debit…

### 167. `woovi_subaccount_transfer`
**Input**: `value`, `fromPixKey`, `fromPixKeyType`, `toPixKey`, `toPixKeyType`, `correlationID`, `account` (opcional)

MOVE DINHEIRO. Transfere entre subcontas. correlationID é a chave de idempotência. Transfer between subaccounts. Transfer between subaccounts Escopo exigido na credencial: SUBACCOUNT_TRANSFER_POST.

### 168. `woovi_subaccount_statement_get`
**Input**: `id`, `skip` (opcional), `limit` (opcional), `start` (opcional), `end` (opcional), `account` (opcional), `ids` (opcional)

Get Sub Account statement. Returns the ledger entries (statement) for a specific subaccount. Escopo exigido na credencial: SUBACCOUNT_STATEMENT_GET. Bulk support: accepts ids for batched execution.

### 169. `woovi_subscription_cancel`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Cancel an Subscription Escopo exigido na credencial: SUBSCRIPTION_CANCEL_PUT.

### 170. `woovi_subscription_get`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Get one subscription Escopo exigido na credencial: SUBSCRIPTION_GET.

### 171. `woovi_subscription_list`
**Input**: `account` (opcional)

Get a list of subscriptions Escopo exigido na credencial: SUBSCRIPTION_GET_LIST.

### 172. `woovi_subscription_create`
**Input**: `customer`, `value`, `name` (opcional), `comment` (opcional), `dayGenerateCharge` (opcional), `frequency` (opcional), `type`, `dayDue` (opcional), `installmentCount` (opcional), `correlationID`, `additionalInfo` (opcional), `pixRecurringOptions` (opcional), `chargeType` (opcional), `account` (opcional)

Create a new Subscription. Endpoint to create a new Subcription Escopo exigido na credencial: SUBSCRIPTION_POST.

### 173. `woovi_subscription_payment_book`
**Input**: `id`, `month`, `year`, `account` (opcional), `ids` (opcional)

Generate the payment book (carnê) of a subscription.

### 174. `woovi_ted_get`
**Input**: `correlationID`, `account` (opcional)

Get a TED. Returns one TED of your company, incoming or outgoing, by the `correlationID` you sent it with. An incoming TED is identified by the nuop Woovi assigned it.

### 175. `woovi_ted_list`
**Input**: `skip` (opcional), `limit` (opcional), `status` (opcional), `type` (opcional), `correlationID` (opcional), `accountId` (opcional), `start` (opcional), `end` (opcional), `account` (opcional)

Get a list of TEDs. TEDs of your company, newest first. Incoming and outgoing TEDs are in the same list; `type` tells them apart.

### 176. `woovi_ted_send`
**Input**: `correlationID`, `value`, `creditParty`, `clientFinality` (opcional), `description` (opcional), `account` (opcional)

MOVE DINHEIRO. Envia uma TED da conta para a conta bancária informada. Depois de executada, a operação não se desfaz. correlationID é a chave de idempotência: repita o MESMO numa nova tentativa. Send a TED. Sends a TE…

### 177. `woovi_ted_refund`
**Input**: `correlationID`, `account` (opcional)

MOVE DINHEIRO. Devolve ao remetente, pelo valor total, uma TED recebida. Depois de executada, a operação não se desfaz. Refund a received TED. Returns a TED your company received to its sender, for the full value. The…

### 178. `woovi_transfer_create`
**Input**: `value`, `fromPixKey`, `toPixKey`, `correlationID`, `account` (opcional)

MOVE DINHEIRO. Transfere entre contas da própria empresa. correlationID é a chave de idempotência: repita o MESMO numa nova tentativa. Create a Transfer. Endpoint to to transfer values between accounts

### 179. `woovi_webhook_delete`
**Input**: `id`, `account` (opcional), `ids` (opcional)

Delete a Webhook. Endpoint to delete a Webhook Escopo exigido na credencial: WEBHOOK_DELETE. Bulk support: accepts ids for batched execution.

### 180. `woovi_webhook_list`
**Input**: `url` (opcional), `account` (opcional)

Get a list of webhooks Escopo exigido na credencial: WEBHOOK_GET_LIST.

### 181. `woovi_webhook_create`
**Input**: `webhook` (opcional), `account` (opcional)

Create a new Webhook. Endpoint to create a new Webhook Escopo exigido na credencial: WEBHOOK_POST.

### 182. `woovi_webhook_event_list`
**Input**: `account` (opcional)

Get a list of webhook events Escopo exigido na credencial: WEBHOOK_EVENTS_GET_LIST.

### 183. `woovi_webhook_ips_get`
**Input**: `account` (opcional)

Get a list of webhook IPs Escopo exigido na credencial: WEBHOOK_IPS_GET.

### 184. `woovi_webhook_public_keys`
**Input**: `account` (opcional)

Get the public keys that verify the webhook signature.

### 185. `woovi_list_accounts`
**Input**: nenhum input

Lista as contas conectadas neste MCP (id, email, label).

## Prompts de exemplo

```
Qual o saldo e o extrato desta semana da minha conta Woovi?
Crie uma cobrança Pix de R$ 150 para o cliente Maria e me mande o link
Prepare um Pix de R$ 80 para esta chave e me mostre antes de pagar
```
