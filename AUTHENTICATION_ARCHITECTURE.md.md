<pre class="overflow-visible! px-0!" data-start="144" data-end="3820"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0 PDq2pG_selectionAnchorContainer"><code><span># CeloHT Authentication Architecture

## Overview

CeloHT uses a security-first authentication architecture designed to protect users, community members, agents, administrators, developers, and platform services.

Authentication is the process of verifying the identity of an actor before granting access to protected CeloHT resources.

CeloHT separates:

- User authentication
- Wallet authentication
- Administrative authentication
- Service-to-service authentication
- Developer authentication
- Session management

The architecture is designed to support Web3-native authentication while maintaining compatibility with conventional application authentication mechanisms.

---

## 1. Authentication Principles

CeloHT follows these principles:

1. Never trust an unauthenticated request.
2. Never expose private keys or authentication secrets.
3. Minimize authentication data collection.
4. Prefer cryptographic wallet verification for blockchain-related operations.
5. Separate authentication from authorization.
6. Use short-lived credentials whenever practical.
7. Require stronger authentication for privileged operations.
8. Log security-relevant authentication events without storing sensitive credentials.
9. Apply rate limiting and abuse protection.
10. Design authentication mechanisms for future scalability.

---

## 2. Authentication Domains

CeloHT may operate across multiple authentication domains.

### 2.1 Public Users

Public users may access:

- Public website pages
- Educational resources
- Public documentation
- Public impact information
- Public blockchain information

These resources generally do not require authentication.

### 2.2 Registered Users

Authenticated users may access protected services such as:

- Personal profiles
- Training progress
- Community services
- Transaction history
- Agent-related services
- Personalized platform features

### 2.3 Wallet Users

Blockchain operations may require wallet-based authentication.

Supported wallet interactions may include:

- Valora
- MiniPay
- WalletConnect-compatible wallets
- Other compatible Celo wallets

Wallet authentication must never require CeloHT to receive or store a user's private key or seed phrase.

### 2.4 Administrators

Administrative accounts require stronger authentication controls.

Administrative privileges may include:

- Platform configuration
- User management
- Agent management
- Content management
- Treasury-related interfaces
- Security operations
- Infrastructure management

Administrative authentication should use multi-factor authentication whenever supported.

---

## 3. Wallet Authentication

CeloHT's Web3 authentication model is based on cryptographic ownership verification.

The platform may issue an authentication challenge containing:

- Random nonce
- Timestamp
- Domain
- Intended application
- Expiration time
- Requested wallet address

The user signs the challenge using their wallet.

The backend verifies the cryptographic signature.

If verification succeeds, the wallet address becomes authenticated for the current session.

### Important Security Rule

CeloHT must never request:

- Seed phrases
- Private keys
- Wallet recovery phrases
- Private signing keys

Users should sign authentication messages directly through their wallet.

---

## 4. Authentication Flow

A typical wallet authentication flow is:

```text
User
  |
  v
CeloHT Application
  |
  | Request authentication challenge
  v
Authentication Service
  |
  | Generate nonce
  v
User Wallet
  |
  | Sign challenge
  v
Authentication Service
  |
  | Verify signature
  v
Session Service
  |
  | Create authenticated session
  v
CeloHT Application</span></code><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></pre></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<hr data-start="3822" data-end="3825">
<h2 data-section-id="3m10pw" data-start="3827" data-end="3849">5. Nonce Management</h2>
<p data-start="3851" data-end="3907">Authentication challenges must use unpredictable nonces.</p>
<p data-start="3909" data-end="3927">Each nonce should:</p>
<ul data-start="3929" data-end="4142">
<li data-section-id="r1205n" data-start="3929" data-end="3994">
Be generated using a cryptographically secure random generator.
</li>
<li data-section-id="1ti2b0y" data-start="3995" data-end="4007">
Be unique.
</li>
<li data-section-id="whkzzu" data-start="4008" data-end="4034">
Have a limited lifetime.
</li>
<li data-section-id="68xry4" data-start="4035" data-end="4084">
Be invalidated after successful authentication.
</li>
<li data-section-id="16luiqw" data-start="4085" data-end="4142">
Be associated with the intended authentication context.
</li>
</ul>
<p data-start="4144" data-end="4174">Nonce reuse must be prevented.</p>
<p data-start="4176" data-end="4213">This protects against replay attacks.</p>
<hr data-start="4215" data-end="4218">
<h2 data-section-id="ls34a8" data-start="4220" data-end="4244">6. Session Management</h2>
<p data-start="4246" data-end="4279">Authenticated sessions should be:</p>
<ul data-start="4281" data-end="4477">
<li data-section-id="1tldvqz" data-start="4281" data-end="4310">
Short-lived where practical
</li>
<li data-section-id="1pvyu6n" data-start="4311" data-end="4322">
Revocable
</li>
<li data-section-id="16yz7mv" data-start="4323" data-end="4360">
Bound to the authenticated identity
</li>
<li data-section-id="wtcydt" data-start="4361" data-end="4397">
Protected against session fixation
</li>
<li data-section-id="1wvx0ds" data-start="4398" data-end="4431">
Protected against session theft
</li>
<li data-section-id="15iqtfl" data-start="4432" data-end="4477">
Invalidated after security-sensitive events
</li>
</ul>
<p data-start="4479" data-end="4528">Session credentials must never be placed in URLs.</p>
<p data-start="4530" data-end="4594">If browser cookies are used, security attributes should include:</p>
<pre class="overflow-visible! px-0!" data-start="4596" data-end="4632"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Secure
HttpOnly
SameSite</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4634" data-end="4652">where appropriate.</p>
<hr data-start="4654" data-end="4657">
<h2 data-section-id="pgepsr" data-start="4659" data-end="4691">7. Token-Based Authentication</h2>
<p data-start="4693" data-end="4759">If CeloHT uses access tokens, the architecture should distinguish:</p>
<h3 data-section-id="1345yex" data-start="4761" data-end="4777">Access Token</h3>
<p data-start="4779" data-end="4811">Used for short-lived API access.</p>
<h3 data-section-id="15paogw" data-start="4813" data-end="4830">Refresh Token</h3>
<p data-start="4832" data-end="4883">Used to obtain a new access token when appropriate.</p>
<p data-start="4885" data-end="4952">Refresh tokens require stronger protection and should be revocable.</p>
<p data-start="4954" data-end="5014">Tokens must not contain sensitive information unnecessarily.</p>
<hr data-start="5016" data-end="5019">
<h2 data-section-id="bxkew3" data-start="5021" data-end="5050">8. Authentication for APIs</h2>
<p data-start="5052" data-end="5088">Protected API endpoints must verify:</p>
<ol data-start="5090" data-end="5247">
<li data-section-id="r872a9" data-start="5090" data-end="5118">
Authentication credential
</li>
<li data-section-id="1c0hvy8" data-start="5119" data-end="5141">
Credential validity
</li>
<li data-section-id="18xskhk" data-start="5142" data-end="5166">
Credential expiration
</li>
<li data-section-id="1r1sx3s" data-start="5167" data-end="5183">
User identity
</li>
<li data-section-id="13uyojw" data-start="5184" data-end="5209">
Required authorization
</li>
<li data-section-id="1wqzrl7" data-start="5210" data-end="5247">
Request integrity where applicable
</li>
</ol>
<p data-start="5249" data-end="5357">Authentication failures should return standardized responses without exposing internal security information.</p>
<hr data-start="5359" data-end="5362">
<h2 data-section-id="1bgi2fd" data-start="5364" data-end="5403">9. Service-to-Service Authentication</h2>
<p data-start="5405" data-end="5487">Internal services should authenticate with each other using dedicated credentials.</p>
<p data-start="5489" data-end="5506">Examples include:</p>
<ul data-start="5508" data-end="5627">
<li data-section-id="1l0vltq" data-start="5508" data-end="5522">
API services
</li>
<li data-section-id="1ky44wz" data-start="5523" data-end="5543">
Background workers
</li>
<li data-section-id="gb9swy" data-start="5544" data-end="5565">
Blockchain services
</li>
<li data-section-id="1kzwm3v" data-start="5566" data-end="5589">
Notification services
</li>
<li data-section-id="svdady" data-start="5590" data-end="5605">
Data services
</li>
<li data-section-id="g7c3l6" data-start="5606" data-end="5627">
Monitoring services
</li>
</ul>
<p data-start="5629" data-end="5657">Service credentials must be:</p>
<ul data-start="5659" data-end="5742">
<li data-section-id="1rnelmp" data-start="5659" data-end="5679">
Unique per service
</li>
<li data-section-id="1v70mce" data-start="5680" data-end="5691">
Rotatable
</li>
<li data-section-id="vnlo8h" data-start="5692" data-end="5709">
Stored securely
</li>
<li data-section-id="vzj5ws" data-start="5710" data-end="5742">
Scoped to required permissions
</li>
</ul>
<hr data-start="5744" data-end="5747">
<h2 data-section-id="1uraeja" data-start="5749" data-end="5785">10. Administrative Authentication</h2>
<p data-start="5787" data-end="5854">Administrative access represents a high-risk authentication domain.</p>
<p data-start="5856" data-end="5877">Recommended controls:</p>
<ul data-start="5879" data-end="6144">
<li data-section-id="anx8qp" data-start="5879" data-end="5908">
Multi-factor authentication
</li>
<li data-section-id="1lqxnf8" data-start="5909" data-end="5958">
Strong password policy where passwords are used
</li>
<li data-section-id="6ptmvu" data-start="5959" data-end="5999">
Hardware security keys where practical
</li>
<li data-section-id="45bjh3" data-start="6000" data-end="6024">
Short session lifetime
</li>
<li data-section-id="ilb8qo" data-start="6025" data-end="6065">
IP/device monitoring where appropriate
</li>
<li data-section-id="ay1hu6" data-start="6066" data-end="6093">
Privileged action logging
</li>
<li data-section-id="giiy0o" data-start="6094" data-end="6144">
Immediate credential revocation after compromise
</li>
</ul>
<p data-start="6146" data-end="6214">Administrative credentials must never be shared between individuals.</p>
<hr data-start="6216" data-end="6219">
<h2 data-section-id="ys7bfg" data-start="6221" data-end="6256">11. Authentication Rate Limiting</h2>
<p data-start="6258" data-end="6314">Authentication endpoints should implement rate limiting.</p>
<p data-start="6316" data-end="6340">Controls should address:</p>
<ul data-start="6342" data-end="6481">
<li data-section-id="18asp4l" data-start="6342" data-end="6358">
Login attempts
</li>
<li data-section-id="1xc6ne3" data-start="6359" data-end="6392">
Signature verification attempts
</li>
<li data-section-id="nugrxc" data-start="6393" data-end="6418">
Password reset requests
</li>
<li data-section-id="5ggr2l" data-start="6419" data-end="6456">
Authentication challenge generation
</li>
<li data-section-id="1cp86x8" data-start="6457" data-end="6481">
Token refresh requests
</li>
</ul>
<p data-start="6483" data-end="6511">Rate limiting should reduce:</p>
<ul data-start="6513" data-end="6602">
<li data-section-id="1qdsgev" data-start="6513" data-end="6534">
Brute-force attacks
</li>
<li data-section-id="ekqopd" data-start="6535" data-end="6556">
Credential stuffing
</li>
<li data-section-id="1de15bg" data-start="6557" data-end="6584">
Denial-of-service attacks
</li>
<li data-section-id="12sytpa" data-start="6585" data-end="6602">
Automated abuse
</li>
</ul>
<hr data-start="6604" data-end="6607">
<h2 data-section-id="xw88zu" data-start="6609" data-end="6632">12. Account Recovery</h2>
<p data-start="6634" data-end="6704">Account recovery mechanisms must avoid creating weaker security paths.</p>
<p data-start="6706" data-end="6738">Recovery procedures may include:</p>
<ul data-start="6740" data-end="6877">
<li data-section-id="1blmizl" data-start="6740" data-end="6765">
Verified email recovery
</li>
<li data-section-id="yan5it" data-start="6766" data-end="6797">
Wallet ownership verification
</li>
<li data-section-id="1ufo2k3" data-start="6798" data-end="6831">
Administrator-assisted recovery
</li>
<li data-section-id="2vit1s" data-start="6832" data-end="6877">
Strong identity verification where required
</li>
</ul>
<p data-start="6879" data-end="6947">Recovery mechanisms must not bypass critical authorization controls.</p>
<hr data-start="6949" data-end="6952">
<h2 data-section-id="1vr647e" data-start="6954" data-end="6983">13. Authentication Logging</h2>
<p data-start="6985" data-end="7042">Security-relevant authentication events should be logged.</p>
<p data-start="7044" data-end="7053">Examples:</p>
<ul data-start="7055" data-end="7256">
<li data-section-id="eyzr10" data-start="7055" data-end="7082">
Successful authentication
</li>
<li data-section-id="1l2m91n" data-start="7083" data-end="7106">
Failed authentication
</li>
<li data-section-id="fxt9fz" data-start="7107" data-end="7130">
Wallet authentication
</li>
<li data-section-id="n14zdr" data-start="7131" data-end="7149">
Session creation
</li>
<li data-section-id="18aauqq" data-start="7150" data-end="7171">
Session termination
</li>
<li data-section-id="10nga0n" data-start="7172" data-end="7193">
Credential rotation
</li>
<li data-section-id="1vwt7ya" data-start="7194" data-end="7210">
Password reset
</li>
<li data-section-id="kuxpjr" data-start="7211" data-end="7224">
MFA changes
</li>
<li data-section-id="141i49g" data-start="7225" data-end="7256">
Administrative authentication
</li>
</ul>
<p data-start="7258" data-end="7280">Logs must not contain:</p>
<ul data-start="7282" data-end="7365">
<li data-section-id="do785g" data-start="7282" data-end="7293">
Passwords
</li>
<li data-section-id="gc0uqp" data-start="7294" data-end="7308">
Private keys
</li>
<li data-section-id="7i3dox" data-start="7309" data-end="7323">
Seed phrases
</li>
<li data-section-id="v2jtog" data-start="7324" data-end="7347">
Authentication tokens
</li>
<li data-section-id="16huizm" data-start="7348" data-end="7365">
Secret API keys
</li>
</ul>
<hr data-start="7367" data-end="7370">
<h2 data-section-id="1wrdhdr" data-start="7372" data-end="7406">14. Authentication Threat Model</h2>
<p data-start="7408" data-end="7431">CeloHT should consider:</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Threat | Mitigation
-- | --
Credential theft | Secure credential storage
Replay attacks | Nonces and expiration
Session theft | Secure cookies and short-lived sessions
Brute force | Rate limiting
Phishing | Clear wallet signing messages
Private-key exposure | Never request private keys
Token leakage | Secure token handling
Account takeover | MFA and monitoring
Service credential theft | Rotation and scoped credentials

</div></div>
<hr data-start="7898" data-end="7901">
<h2 data-section-id="14j3r76" data-start="7903" data-end="7938">15. Wallet Security Requirements</h2>
<p data-start="7940" data-end="7998">CeloHT wallet integrations must follow these requirements:</p>
<ul data-start="8000" data-end="8291">
<li data-section-id="pphr1g" data-start="8000" data-end="8029">
Never request seed phrases.
</li>
<li data-section-id="q4ifdg" data-start="8030" data-end="8059">
Never request private keys.
</li>
<li data-section-id="3ekl8k" data-start="8060" data-end="8099">
Never silently initiate transactions.
</li>
<li data-section-id="6ehpa0" data-start="8100" data-end="8137">
Clearly display transaction intent.
</li>
<li data-section-id="8ykn33" data-start="8138" data-end="8174">
Clearly identify signing requests.
</li>
<li data-section-id="1quxco1" data-start="8175" data-end="8210">
Verify chain/network information.
</li>
<li data-section-id="1osc44n" data-start="8211" data-end="8239">
Validate wallet addresses.
</li>
<li data-section-id="1ekzhzy" data-start="8240" data-end="8291">
Protect against malicious transaction parameters.
</li>
</ul>
<hr data-start="8293" data-end="8296">
<h2 data-section-id="m8gmw1" data-start="8298" data-end="8331">16. Authentication and Privacy</h2>
<p data-start="8333" data-end="8373">Authentication data should be minimized.</p>
<p data-start="8375" data-end="8455">CeloHT should collect only information required to operate the relevant service.</p>
<p data-start="8457" data-end="8576">Wallet addresses should be treated as potentially sensitive identifiers even though blockchain transactions are public.</p>
<p data-start="8578" data-end="8636">Authentication data must follow the principles defined in:</p>
<p data-start="8638" data-end="8655"><code data-start="8638" data-end="8655">DATA_PRIVACY.md</code></p>
<hr data-start="8657" data-end="8660">
<h2 data-section-id="1cwx28o" data-start="8662" data-end="8701">17. Authentication Incident Response</h2>
<p data-start="8703" data-end="8777">If authentication infrastructure is compromised, CeloHT should be able to:</p>
<ol data-start="8779" data-end="9049">
<li data-section-id="eawx7a" data-start="8779" data-end="8813">
Revoke compromised credentials.
</li>
<li data-section-id="18320p5" data-start="8814" data-end="8846">
Invalidate affected sessions.
</li>
<li data-section-id="ouwxey" data-start="8847" data-end="8877">
Rotate service credentials.
</li>
<li data-section-id="1cbvmn0" data-start="8878" data-end="8908">
Review authentication logs.
</li>
<li data-section-id="2sbvys" data-start="8909" data-end="8939">
Identify affected accounts.
</li>
<li data-section-id="1rkn3yr" data-start="8940" data-end="8989">
Notify relevant stakeholders when appropriate.
</li>
<li data-section-id="1pnn60i" data-start="8990" data-end="9015">
Document the incident.
</li>
<li data-section-id="2sj9gi" data-start="9016" data-end="9049">
Implement corrective controls.
</li>
</ol>
<hr data-start="9051" data-end="9054">
<h2 data-section-id="ts1rp4" data-start="9056" data-end="9084">18. Security Requirements</h2>
<p data-start="9086" data-end="9142">Production authentication infrastructure should enforce:</p>
<ul data-start="9144" data-end="9356">
<li data-section-id="16pe7vn" data-start="9144" data-end="9151">
HTTPS
</li>
<li data-section-id="1yl7c8d" data-start="9152" data-end="9179">
Secure credential storage
</li>
<li data-section-id="1xuhe6k" data-start="9180" data-end="9213">
Strong cryptographic primitives
</li>
<li data-section-id="rz3npu" data-start="9214" data-end="9241">
Secure session management
</li>
<li data-section-id="f1p1nj" data-start="9242" data-end="9257">
Rate limiting
</li>
<li data-section-id="1vf69eu" data-start="9258" data-end="9273">
Audit logging
</li>
<li data-section-id="10nga0n" data-start="9274" data-end="9295">
Credential rotation
</li>
<li data-section-id="1fdz6g" data-start="9296" data-end="9313">
Least privilege
</li>
<li data-section-id="1usj3d1" data-start="9314" data-end="9334">
Dependency updates
</li>
<li data-section-id="xhv8cy" data-start="9335" data-end="9356">
Security monitoring
</li>
</ul>
<hr data-start="9358" data-end="9361">
<h2 data-section-id="1od5eai" data-start="9363" data-end="9390">19. Architecture Summary</h2>
<p data-start="9392" data-end="9453">CeloHT authentication is designed around three core concepts:</p>
<pre class="overflow-visible! px-0!" data-start="9455" data-end="9542"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>IDENTITY
   |
   v
AUTHENTICATION
   |
   v
SESSION
   |
   v
AUTHORIZATION</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9544" data-end="9592">Authentication establishes <strong data-start="9571" data-end="9591">who the actor is</strong>.</p>
<p data-start="9594" data-end="9656">Authorization determines <strong data-start="9619" data-end="9655">what that actor is allowed to do</strong>.</p>
<p data-start="9658" data-end="9704">These systems must remain logically separated.</p>
<hr data-start="9706" data-end="9709">
<h2 data-section-id="d0olg4" data-start="9711" data-end="9739">20. Related Documentation</h2>
<ul data-start="9741" data-end="9929">
<li data-section-id="1hbwrqc" data-start="9741" data-end="9767">
<code data-start="9743" data-end="9767">AUTHORIZATION_MODEL.md</code>
</li>
<li data-section-id="13eqn9u" data-start="9768" data-end="9798">
<code data-start="9770" data-end="9798">SMART_CONTRACT_SECURITY.md</code>
</li>
<li data-section-id="1lnda12" data-start="9799" data-end="9818">
<code data-start="9801" data-end="9818">DATA_PRIVACY.md</code>
</li>
<li data-section-id="187h1uh" data-start="9819" data-end="9834">
<code data-start="9821" data-end="9834">SECURITY.md</code>
</li>
<li data-section-id="1cssf35" data-start="9835" data-end="9852">
<code data-start="9837" data-end="9852">GOVERNANCE.md</code>
</li>
<li data-section-id="czlmut" data-start="9853" data-end="9875">
<code data-start="9855" data-end="9875">NO_TOKEN_POLICY.md</code>
</li>
<li data-section-id="1y5uowa" data-start="9876" data-end="9905">
<code data-start="9878" data-end="9905">BLOCKCHAIN_INTEGRATION.md</code>
</li>
<li data-section-id="1iy72al" data-start="9906" data-end="9929">
<code data-start="9908" data-end="9929">API_ARCHITECTURE.md</code>
</li>
</ul>
<hr data-start="9931" data-end="9934">
<h2 data-section-id="18lxos1" data-start="9936" data-end="9945">Status</h2>
<p data-start="9947" data-end="10104"><strong data-start="9947" data-end="9960">Document:</strong> Authentication Architecture<br data-start="9988" data-end="9991">
<strong data-start="9991" data-end="10003">Project:</strong> CeloHT<br data-start="10010" data-end="10013">
<strong data-start="10013" data-end="10032">Classification:</strong> Technical / Security Documentation<br data-start="10067" data-end="10070">
<strong data-start="10070" data-end="10081">Status:</strong> Architecture Reference</p>