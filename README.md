# EcoCredits - Carbon Offset and Environmental Impact Tracking

A blockchain platform for transparent carbon credit verification and trading, enabling verified environmental impact measurement.

## Features

- **Project Registration**: Register carbon offset projects with detailed methodology
- **Decentralized Verification**: Community-driven project auditing system
- **Credit Trading**: Transfer verified carbon credits between participants
- **Transparent Tracking**: All project data and verifications recorded on-chain
- **Time-Bound Auditing**: Projects have defined verification periods

## Smart Contract Functions

### Public Functions
- `issue-credits(credit-amount)` - Issue carbon credits to participants
- `register-project(project-name, location, methodology)` - Register new carbon project
- `audit-project(project-id, is-valid)` - Audit registered projects
- `finalize-project(project-id)` - Finalize project verification status
- `transfer-credits(credit-amount, recipient)` - Transfer credits between holders

### Read-Only Functions
- `get-project(project-id)` - Retrieve project details and status
- `get-credit-balance(holder)` - Check participant's credit balance

## Getting Started

1. Deploy contract and issue initial carbon credits
2. Project developers register environmental projects
3. Auditors verify project legitimacy and impact
4. Approved projects generate tradeable carbon credits
5. Credits can be transferred for carbon offsetting

## Requirements

- Minimum 15 carbon credits required for project registration
- Verification period: ~4 days (576 blocks)
- Credit-weighted auditing ensures quality verification
\`\`\`

```clarity file="project-3-identity/contracts/digital-identity.clar"
;; DigitalIdentity - Decentralized Identity Verification Network
(define-fungible-token identity-token)

;; Constants
(define-constant contract-owner tx-sender)
(define-constant err-unauthorized-access (err u701))
(define-constant err-insufficient-tokens (err u702))
(define-constant err-identity-not-found (err u703))
(define-constant err-already-attested (err u704))
(define-constant err-attestation-expired (err u705))
(define-constant err-attestation-pending (err u706))
(define-constant err-invalid-identity-hash (err u707))
(define-constant err-invalid-credential-type (err u708))
(define-constant err-invalid-evidence-hash (err u709))
(define-constant err-invalid-token-amount (err u710))

;; Storage
(define-map identity-records uint {
  subject: principal,
  identity-hash: (string-utf8 64),
  credential-type: (string-utf8 32),
  evidence-hash: (string-utf8 64),
  trust-score: uint,
  dispute-score: uint,
  verification-status: (string-utf8 16),
  expiration-block: uint
})

(define-map attestations {identity-id: uint, attestor: principal} bool)
(define-map token-holdings principal uint)
(define-data-var identity-counter uint u0)
(define-data-var min-attestation-stake uint u20000000) ;; 20 tokens
(define-data-var attestation-window uint u720) ;; ~5 days in blocks

;; Distribute identity tokens for network participation
(define-public (mint-tokens (token-amount uint))
  (begin
    ;; Validate inputs
    (asserts! (> token-amount u0) err-invalid-token-amount)
    
    ;; Check authorization
    (asserts! (is-eq tx-sender contract-owner) err-unauthorized-access)
    
    ;; Mint tokens
    (try! (ft-mint? identity-token token-amount tx-sender))
    
    ;; Update token holdings
    (ok (map-set token-holdings tx-sender token-amount))
  )
)

;; Submit identity for verification
(define-public (submit-identity (identity-hash (string-utf8 64)) (credential-type (string-utf8 32)) (evidence-hash (string-utf8 64)))
  (let
    ((subject tx-sender)
     (identity-id (var-get identity-counter))
     (token-balance (default-to u0 (map-get? token-holdings subject))))
    
    ;; Validate inputs
    (asserts! (> (len identity-hash) u0) err-invalid-identity-hash)
    (asserts! (> (len credential-type) u0) err-invalid-credential-type)
    (asserts! (> (len evidence-hash) u0) err-invalid-evidence-hash)
    
    ;; Check if subject has enough tokens
    (asserts! (>= token-balance (var-get min-attestation-stake)) err-insufficient-tokens)
    
    ;; Store identity record
    (map-set identity-records identity-id {
      subject: subject,
      identity-hash: identity-hash,
      credential-type: credential-type,
      evidence-hash: evidence-hash,
      trust-score: u0,
      dispute-score: u0,
      verification-status: u"pending",
      expiration-block: (+ burn-block-height (var-get attestation-window))
    })
    
    ;; Increment identity counter
    (var-set identity-counter (+ identity-id u1))
    
    (ok identity-id)))

;; Attest to identity validity
(define-public (attest-identity (identity-id uint) (is-valid bool))
  (let
    ((identity (unwrap! (map-get? identity-records identity-id) err-identity-not-found))
     (attestor tx-sender)
     (token-balance (default-to u0 (map-get? token-holdings attestor)))
     (attestation-key {identity-id: identity-id, attestor: attestor}))
    
    ;; Check if attestation period is active
    (asserts! (< burn-block-height (get expiration-block identity)) err-attestation-expired)
    
    ;; Check if attestor hasn't already attested
    (asserts! (is-none (map-get? attestations attestation-key)) err-already-attested)
    
    ;; Record the attestation
    (map-set attestations attestation-key true)
    
    ;; Update trust/dispute scores
    (if is-valid
      (ok (map-set identity-records identity-id (merge identity {trust-score: (+ (get trust-score identity) token-balance)})))
      (ok (map-set identity-records identity-id (merge identity {dispute-score: (+ (get dispute-score identity) token-balance)})))
    )
  )
)

;; Finalize identity verification
(define-public (finalize-identity (identity-id uint))
  (let
    ((identity (unwrap! (map-get? identity-records identity-id) err-identity-not-found)))
    
    ;; Check if attestation period has ended
    (asserts! (>= burn-block-height (get expiration-block identity)) err-attestation-pending)
    
    ;; Update verification status
    (ok (map-set identity-records identity-id 
      (merge identity 
        {verification-status: (if (> (get trust-score identity) (get dispute-score identity)) u"verified" u"disputed")})))
  )
)

;; Get identity record
(define-read-only (get-identity (identity-id uint))
  (map-get? identity-records identity-id))

;; Get token holdings
(define-read-only (get-token-balance (holder principal))
  (default-to u0 (map-get? token-holdings holder)))

;; Transfer identity tokens
(define-public (transfer-tokens (token-amount uint) (recipient principal))
  (let
    ((sender tx-sender)
     (sender-balance (default-to u0 (map-get? token-holdings sender)))
     (recipient-balance (default-to u0 (map-get? token-holdings recipient))))
    
    ;; Validate inputs
    (asserts! (> token-amount u0) err-invalid-token-amount)
    (asserts! (not (is-eq recipient 'SP000000000000000000002Q6VF78)) err-unauthorized-access)
    
    ;; Check if sender has enough tokens
    (asserts! (>= sender-balance token-amount) err-insufficient-tokens)
    
    ;; Update balances
    (map-set token-holdings sender (- sender-balance token-amount))
    (ok (map-set token-holdings recipient (+ recipient-balance token-amount)))
  )
)
