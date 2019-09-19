This gem is modeled on the [Nedbank Market Place APIs](https://apim.nedbank.co.za/static/docs)

This is the quick and dirty guide for the tl;dr crew. For the RTFM guys see [Getting Started](Getting-Started.md)

### Configuration
```ruby
# config/initializers/nedbank_api.rb

NedbankApi.configure do |config|
  config.client_id = [PROVIDED_CLIENT_ID]
  config.client_secret = [PROVIDED_CLIENT_SECRET]
  config.oauth_redirect_url = [OAUTH REDIRECT URL]
  config.api_endpoint = 'https://api.nedbank.co.za/apimarket/sandbox' # Default - optional
end
```

### Authorising a payment
```ruby
# Request token
NedbankApi::AuthorisationsApi.new.request_token_light

# Create payment intent
payment = NedbankApi::PaymentsApi.create_intent(request_body: payment_batch)

# Redirect to Nedbank Authorisation Page
redirect_to NedbankApi::AuthenticationsApi.authorise_url(
    intentid: payment.Data.PaymentId,
    state: [CALLBACK IDENTIFIER],
    redirect_uri: 'https://yourapp.co.za/handle/auth/'
  )
```

### Submitting a payment
```ruby
# Request token (heavy)
NedbankApi::AuthenticationsApi.request_token_heavy(request_body: { code: params[:code] })

# Submit the payment batch
NedbankApi::PaymentsApi.submit_payment(request_body: payment_batch)

```

**[2. Getting Started](https://github.com/jono-booth/nedbank_api/wiki/Getting-Started)**
