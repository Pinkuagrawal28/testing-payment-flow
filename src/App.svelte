<script>
  let step = 0;
  let flowType = "instant";

  let paymentId = null;
  let responseData = null;
  let error = null;
  let loading = false;

  const apiKey = import.meta.env.VITE_JUSPAY_API_KEY;

  // Customer data
  let customerId = null;
  let customerName = "John Doe";
  let customerEmail = "john.doe@example.com";

  // Payment Intent data
  let amount = 6540;
  let currency = "USD";
  const availableCurrencies = [
    "AED",
    "AFN",
    "ALL",
    "AMD",
    "ANG",
    "AOA",
    "ARS",
    "AUD",
    "AWG",
    "AZN",
    "BAM",
    "BBD",
    "BDT",
    "BGN",
    "BHD",
    "BIF",
    "BMD",
    "BND",
    "BOB",
    "BRL",
    "BSD",
    "BTN",
    "BWP",
    "BYN",
    "BZD",
    "CAD",
    "CDF",
    "CHF",
    "CLF",
    "CLP",
    "CNY",
    "COP",
    "CRC",
    "CUC",
    "CUP",
    "CVE",
    "CZK",
    "DJF",
    "DKK",
    "DOP",
    "DZD",
    "EGP",
    "ERN",
    "ETB",
    "EUR",
    "FJD",
    "FKP",
    "GBP",
    "GEL",
    "GHS",
    "GIP",
    "GMD",
    "GNF",
    "GTQ",
    "GYD",
    "HKD",
    "HNL",
    "HRK",
    "HTG",
    "HUF",
    "IDR",
    "ILS",
    "INR",
    "IQD",
    "IRR",
    "ISK",
    "JMD",
    "JOD",
    "JPY",
    "KES",
    "KGS",
    "KHR",
    "KMF",
    "KPW",
    "KRW",
    "KWD",
    "KYD",
    "KZT",
    "LAK",
    "LBP",
    "LKR",
    "LRD",
    "LSL",
    "LYD",
    "MAD",
    "MDL",
    "MGA",
    "MKD",
    "MMK",
    "MNT",
    "MOP",
    "MRU",
    "MUR",
    "MVR",
    "MWK",
    "MXN",
    "MYR",
    "MZN",
    "NAD",
    "NGN",
    "NIO",
    "NOK",
    "NPR",
    "NZD",
    "OMR",
    "PAB",
    "PEN",
    "PGK",
    "PHP",
    "PKR",
    "PLN",
    "PYG",
    "QAR",
    "RON",
    "RSD",
    "RUB",
    "RWF",
    "SAR",
    "SBD",
    "SCR",
    "SDG",
    "SEK",
    "SGD",
    "SHP",
    "SLE",
    "SLL",
    "SOS",
    "SRD",
    "SSP",
    "STD",
    "STN",
    "SVC",
    "SYP",
    "SZL",
    "THB",
    "TJS",
    "TMT",
    "TND",
    "TOP",
    "TRY",
    "TTD",
    "TWD",
    "TZS",
    "UAH",
    "UGX",
    "USD",
    "UYU",
    "UZS",
    "VES",
    "VND",
    "VUV",
    "WST",
    "XAF",
    "XCD",
    "XOF",
    "XPF",
    "YER",
    "ZAR",
    "ZMW",
    "ZWL",
  ];
  let futureUsage = "off_session";

  // Card details data
  let cardDetails = {
    card_number: "4242424242424242",
    card_exp_month: "12",
    card_exp_year: "26",
    card_holder_name: "John Doe",
    card_cvc: "123",
  };
  let billingDetails = {
    address: {
      line1: "123 Main Street",
      city: "San Francisco",
      state: "CA",
      zip: "94111",
      country: "US",
    },
    email: "john.doe@example.com",
    phone: {
      number: "5551234567",
      country_code: "+1",
    },
  };

  function selectFlow(type) {
    flowType = type;
    if (type === "instant") {
      step = 1;
    } else {
      step = 0.5; // Go to customer creation step
    }
  }

  async function createCustomer() {
    loading = true;
    error = null;
    try {
      const res = await fetch("/api/customers", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "api-key": apiKey,
        },
        body: JSON.stringify({ email: customerEmail, name: customerName }),
      });
      const data = await res.json();
      if (!res.ok) {
        throw new Error(data.error_message || "Failed to create customer");
      }
      responseData = data;
      customerId = data.customer_id;
      step = 1; // Proceed to payment creation
    } catch (e) {
      error = e.message;
    } finally {
      loading = false;
    }
  }

  async function createPayment() {
    loading = true;
    error = null;
    try {
      let payload = { amount, currency };
      if (flowType === "returning") {
        payload.customer_id = customerId;
        payload.setup_future_usage = futureUsage;
      }

      const res = await fetch("/api/payments", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "api-key": apiKey,
        },
        body: JSON.stringify(payload),
      });
      const data = await res.json();
      if (!res.ok) {
        throw new Error(data.error_message || "Failed to create payment");
      }
      responseData = data;
      paymentId = data.payment_id;
      step = 2;
    } catch (e) {
      error = e.message;
    } finally {
      loading = false;
    }
  }

  async function collectPaymentDetails() {
    loading = true;
    error = null;
    try {
      const res = await fetch(`/api/payments/${paymentId}`, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "api-key": apiKey,
        },
        body: JSON.stringify({
          payment_method: "card",
          payment_method_type: "credit",
          payment_method_data: { card: cardDetails },
          billing: billingDetails,
        }),
      });
      const data = await res.json();
      if (!res.ok) {
        throw new Error(
          data.error_message || "Failed to collect payment details"
        );
      }
      responseData = data;
      step = 3;
    } catch (e) {
      error = e.message;
    } finally {
      loading = false;
    }
  }

  async function confirmPayment() {
    loading = true;
    error = null;
    try {
      const res = await fetch(`/api/payments/${paymentId}/confirm`, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "api-key": apiKey,
        },
        body: JSON.stringify({
          customer_acceptance: {
            acceptance_type: "online",
            accepted_at: new Date().toISOString(),
            online: {
              ip_address: "127.0.0.1",
              user_agent: navigator.userAgent,
            },
          },
        }),
      });
      const data = await res.json();
      if (!res.ok) {
        throw new Error(data.error_message || "Failed to confirm payment");
      }
      responseData = data;
      step = 4;
    } catch (e) {
      error = e.message;
    } finally {
      loading = false;
    }
  }

  function reset() {
    step = 0;
    paymentId = null;
    responseData = null;
    error = null;
    customerId = null;
    flowType = "instant";
  }
</script>

<main>
  <div class="header">
    <h1>Juspay Payment Flow</h1>
    <p>A demonstration of a multi-step payment process.</p>
  </div>

  <div class="container">
    {#if step > 0}
      <div class="flow-steps">
        {#if flowType === "returning"}
          <div class="step" class:active={step >= 0.5}>
            <div class="step-number">C</div>
            <div class="step-label">Create Customer</div>
          </div>
          <div class="step-connector" />
        {/if}
        <div class="step" class:active={step >= 1}>
          <div class="step-number">1</div>
          <div class="step-label">Create Payment</div>
        </div>
        <div class="step-connector" />
        <div class="step" class:active={step >= 2}>
          <div class="step-number">2</div>
          <div class="step-label">Submit Details</div>
        </div>
        <div class="step-connector" />
        <div class="step" class:active={step >= 3}>
          <div class="step-number">3</div>
          <div class="step-label">Confirm</div>
        </div>
        <div class="step-connector" />
        <div class="step" class:active={step >= 4}>
          <div class="step-number">4</div>
          <div class="step-label">Success</div>
        </div>
      </div>
    {/if}

    <div class="content-wrapper">
      {#if step === 0}
        <div class="form-container card text-center">
          <h2>Choose a Payment Flow</h2>
          <p>Select how you would like to proceed with the payment.</p>
          <div class="grid-2">
            <button on:click={() => selectFlow("instant")}
              >Instant Pay (Guest)</button
            >
            <button on:click={() => selectFlow("returning")}
              >Pay & Save for Future</button
            >
          </div>
        </div>
      {:else if step === 0.5}
        <div class="form-container card">
          <h2>Create a Customer Profile</h2>
          <p>Enter your details to save them for future payments.</p>
          <div class="form-group">
            <label for="customerName">Name</label>
            <input id="customerName" type="text" bind:value={customerName} />
          </div>
          <div class="form-group">
            <label for="customerEmail">Email</label>
            <input id="customerEmail" type="email" bind:value={customerEmail} />
          </div>
          <button on:click={createCustomer} disabled={loading}>
            {#if loading}<div class="spinner" />
              Creating...{:else}Create Customer & Proceed{/if}
          </button>
        </div>
      {:else if step === 1}
        <div class="form-container card">
          <h2>Step 1: Create a Payment Intent</h2>
          {#if flowType === "returning"}
            <p>Creating payment for customer: <strong>{customerId}</strong></p>
          {:else}
            <p>Specify the amount and currency to initiate the transaction.</p>
          {/if}
          <div class="form-group">
            <label for="amount">Amount</label>
            <input id="amount" type="number" bind:value={amount} />
          </div>
          <div class="form-group">
            <label for="currency">Currency</label>
            <select id="currency" bind:value={currency}>
              {#each availableCurrencies as currencyCode}<option
                  value={currencyCode}>{currencyCode}</option
                >{/each}
            </select>
          </div>
          {#if flowType === "returning"}
            <div class="form-group">
              <label for="futureUsage">Future Usage Type</label>
              <select id="futureUsage" bind:value={futureUsage}>
                <option value="on_session">On Session</option>
                <option value="off_session">Off Session</option>
              </select>
              <small
                >Use 'On Session' if you will be present for future payments,
                'Off Session' for subscriptions.</small
              >
            </div>
          {/if}
          <button on:click={createPayment} disabled={loading}>
            {#if loading}<div class="spinner" />
              Creating...{:else}Create Payment{/if}
          </button>
        </div>
      {:else if step === 2}
        <div class="form-container card">
          <h2>Step 2: Collect Payment & Billing Details</h2>
          <p>
            Your Payment ID is <strong>{paymentId}</strong>. Please fill in the
            details below.
          </p>
          <fieldset>
            <legend>Card Details</legend>
            <div class="form-group">
              <label for="card_holder_name">Cardholder Name</label><input
                id="card_holder_name"
                type="text"
                bind:value={cardDetails.card_holder_name}
                placeholder="John Doe"
              />
            </div>
            <div class="form-group">
              <label for="card_number">Card Number</label><input
                id="card_number"
                type="text"
                bind:value={cardDetails.card_number}
                placeholder="4242 4242 4242 4242"
              />
            </div>
            <div class="grid-2">
              <div class="form-group">
                <label for="card_exp_month">Expiry Month</label><input
                  id="card_exp_month"
                  type="text"
                  bind:value={cardDetails.card_exp_month}
                  placeholder="12"
                />
              </div>
              <div class="form-group">
                <label for="card_exp_year">Expiry Year</label><input
                  id="card_exp_year"
                  type="text"
                  bind:value={cardDetails.card_exp_year}
                  placeholder="26"
                />
              </div>
            </div>
            <div class="form-group">
              <label for="card_cvc">CVC</label><input
                id="card_cvc"
                type="text"
                bind:value={cardDetails.card_cvc}
                placeholder="123"
              />
            </div>
          </fieldset>
          <fieldset>
            <legend>Billing Details</legend>
            <div class="form-group">
              <label for="email">Email</label><input
                id="email"
                type="email"
                bind:value={billingDetails.email}
                placeholder="john.doe@example.com"
              />
            </div>
            <div class="form-group">
              <label for="line1">Address</label><input
                id="line1"
                type="text"
                bind:value={billingDetails.address.line1}
                placeholder="123 Main Street"
              />
            </div>
            <div class="grid-2">
              <div class="form-group">
                <label for="city">City</label><input
                  id="city"
                  type="text"
                  bind:value={billingDetails.address.city}
                  placeholder="San Francisco"
                />
              </div>
              <div class="form-group">
                <label for="state">State</label><input
                  id="state"
                  type="text"
                  bind:value={billingDetails.address.state}
                  placeholder="CA"
                />
              </div>
            </div>
          </fieldset>
          <button on:click={collectPaymentDetails} disabled={loading}>
            {#if loading}<div class="spinner" />
              Submitting...{:else}Submit Payment Details{/if}
          </button>
        </div>
      {:else if step === 3}
        <div class="form-container card text-center">
          <h2>Step 3: Confirm the Payment</h2>
          <p>Payment ID: <strong>{paymentId}</strong></p>
          <button on:click={confirmPayment} disabled={loading}>
            {#if loading}<div class="spinner" />
              Confirming...{:else}Confirm Payment{/if}
          </button>
        </div>
      {:else if step === 4}
        <div class="form-container card text-center">
          <h2>✅ Payment Succeeded!</h2>
          <p>Thank you! Your payment has been processed successfully.</p>
          <p>Payment ID: <strong>{paymentId}</strong></p>
          {#if flowType === "returning"}<p>
              Your Customer ID is <strong>{customerId}</strong>
            </p>{/if}
          <button on:click={reset}>Start New Payment</button>
        </div>
      {/if}

      {#if error}
        <div class="error card"><p><strong>Error:</strong> {error}</p></div>
      {/if}

      {#if responseData}
        <div class="response card">
          <h3>Last API Response:</h3>
          <pre>{JSON.stringify(responseData, null, 2)}</pre>
        </div>
      {/if}
    </div>
  </div>
</main>

<style>
  :root {
    --primary-color: #673ab7;
    --primary-light: #ede7f6;
    --secondary-color: #4caf50;
    --text-color: #333;
    --light-gray: #f4f4f7;
    --border-color: #e0e0e0;
    --error-bg: #f8d7da;
    --error-text: #721c24;
    --border-radius: 8px;
    --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  }
  main {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
      Helvetica, Arial, sans-serif;
    color: var(--text-color);
    background-color: var(--light-gray);
    padding: 2em;
  }
  .header {
    text-align: center;
    margin-bottom: 2rem;
  }
  .header h1 {
    font-size: 2.5rem;
    font-weight: 700;
    color: var(--primary-color);
  }
  .container {
    max-width: 700px;
    margin: 0 auto;
  }
  .flow-steps {
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 2rem;
  }
  .step {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    color: #999;
    font-weight: 600;
    transition: color 0.3s;
  }
  .step.active {
    color: var(--primary-color);
  }
  .step-number {
    width: 30px;
    height: 30px;
    border-radius: 50%;
    background-color: #ccc;
    color: white;
    display: grid;
    place-items: center;
    font-weight: bold;
    margin-bottom: 0.5rem;
    transition: background-color 0.3s;
  }
  .step.active .step-number {
    background-color: var(--primary-color);
  }
  .step-label {
    font-size: 0.9rem;
  }
  .step-connector {
    flex-grow: 1;
    max-width: 50px;
    height: 2px;
    background-color: #ccc;
    margin: 0 1rem;
    transform: translateY(-1rem);
  }
  .card {
    background-color: white;
    border-radius: var(--border-radius);
    box-shadow: var(--shadow);
    padding: 2rem;
    margin-bottom: 1.5rem;
  }
  .content-wrapper {
    margin-top: 2rem;
  }
  .form-container h2 {
    margin-top: 0;
    font-size: 1.5rem;
    font-weight: 600;
  }
  .form-container p {
    margin-bottom: 1.5rem;
    color: #666;
  }
  .form-group {
    margin-bottom: 1rem;
  }
  .form-group label {
    display: block;
    font-weight: 600;
    margin-bottom: 0.5rem;
  }
  .form-group small {
    color: #666;
    font-size: 0.8rem;
    margin-top: 0.25rem;
    display: block;
  }
  input[type="text"],
  input[type="number"],
  input[type="email"],
  select {
    width: 100%;
    padding: 0.8em;
    border: 1px solid var(--border-color);
    border-radius: 4px;
    font-size: 1em;
    box-sizing: border-box;
    background-color: white;
    color: var(--text-color);
  }
  input:focus,
  select:focus {
    outline: none;
    border-color: var(--primary-color);
    box-shadow: 0 0 0 2px var(--primary-light);
  }
  select option {
    color: var(--text-color);
  }
  fieldset {
    border: 1px solid var(--border-color);
    border-radius: var(--border-radius);
    padding: 1.5rem;
    margin-bottom: 1.5rem;
  }
  legend {
    font-weight: 600;
    padding: 0 0.5rem;
    color: var(--primary-color);
  }
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
  button {
    width: 100%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    padding: 0.9em 1.5em;
    border: none;
    border-radius: 4px;
    background-color: var(--primary-color);
    color: white;
    font-size: 1em;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 0.2s;
  }
  button:hover {
    background-color: #5a2dab;
  }
  button:disabled {
    background-color: #aaa;
    cursor: not-allowed;
  }
  .text-center {
    text-align: center;
  }
  .response {
    background-color: #2d2d2d;
    color: #f1f1f1;
  }
  .response h3 {
    color: white;
    margin-top: 0;
    border-bottom: 1px solid #555;
    padding-bottom: 0.5rem;
  }
  .error {
    background-color: var(--error-bg);
    color: var(--error-text);
  }
  pre {
    white-space: pre-wrap;
    word-wrap: break-word;
    font-family: "Fira Code", monospace;
    font-size: 0.9rem;
  }
  .spinner {
    width: 18px;
    height: 18px;
    border: 2px solid rgba(255, 255, 255, 0.3);
    border-top-color: white;
    border-radius: 50%;
    animation: spin 1s linear infinite;
  }
  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }
</style>
