# Usage & Billing

## Usage Tab

The Usage tab lets you check credit balances and spending for providers that support billing APIs.

## Checking Balances

For supported providers (OpenAI, Anthropic, xAI, OpenRouter), you can see:
- Current credit balance
- Usage this billing period
- A link to the provider's billing dashboard

Click **Refresh** to fetch the latest balance.

## Admin Keys

Some providers require a separate **admin API key** to access billing information. This is different from the key used for model access.

To set up an admin key:

1. Go to the Usage tab
2. Click the key icon next to the provider
3. Enter your admin/billing API key
4. Authenticate with Touch ID (or password)
5. The balance will now show

Not all providers require a separate admin key — some use the same key for both model access and billing.

To remove an admin key, click the key icon again and select **Remove**.

## Supported Billing APIs

| Provider | Admin Key Required | What It Shows |
|----------|-------------------|---------------|
| OpenAI | No | Credit balance, usage |
| Anthropic | Yes (admin key) | Credit balance |
| xAI | No | Credit balance |
| OpenRouter | No | Credit balance, usage |
