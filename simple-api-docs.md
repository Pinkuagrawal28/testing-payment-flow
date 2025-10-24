# Step 1: Create a Payment Intent

```curl
curl --request POST \
  --url http://localhost:8080/payments \
  --header 'Content-Type: application/json' \
  --header 'api-key: <api-key>' \
  --data '{
  "amount": 6540,
  "currency": "USD"
}'
```

Respone:

```json
{
  "payment_id": "pay_enQcjZk1vsmZ8r90qNuQ",
  "merchant_id": "merchant_1761156106",
  "status": "requires_payment_method",
  "amount": 754,
  "net_amount": 754,
  "shipping_cost": null,
  "amount_capturable": 754,
  "amount_received": null,
  "connector": null,
  "client_secret": "pay_enQcjZk1vsmZ8r90qNuQ_secret_l88yHxwuGcjrp4QfXAHv",
  "created": "2025-10-23T12:14:08.730Z",
  "currency": "USD",
  "customer_id": null,
  "customer": null,
  "description": null,
  "refunds": null,
  "disputes": null,
  "mandate_id": null,
  "mandate_data": null,
  "setup_future_usage": null,
  "off_session": null,
  "capture_on": null,
  "capture_method": null,
  "payment_method": null,
  "payment_method_data": null,
  "payment_token": null,
  "shipping": null,
  "billing": null,
  "order_details": null,
  "email": null,
  "name": null,
  "phone": null,
  "return_url": null,
  "authentication_type": null,
  "statement_descriptor_name": null,
  "statement_descriptor_suffix": null,
  "next_action": null,
  "cancellation_reason": null,
  "error_code": null,
  "error_message": null,
  "unified_code": null,
  "unified_message": null,
  "payment_experience": null,
  "payment_method_type": null,
  "connector_label": null,
  "business_country": null,
  "business_label": "default",
  "business_sub_label": null,
  "allowed_payment_method_types": null,
  "ephemeral_key": null,
  "manual_retry_allowed": null,
  "connector_transaction_id": null,
  "frm_message": null,
  "metadata": null,
  "connector_metadata": null,
  "feature_metadata": null,
  "reference_id": null,
  "payment_link": null,
  "profile_id": "pro_0vW6pCLXxel1wiVmsSIm",
  "surcharge_details": null,
  "attempt_count": 1,
  "merchant_decision": null,
  "merchant_connector_id": null,
  "incremental_authorization_allowed": null,
  "authorization_count": null,
  "incremental_authorizations": null,
  "external_authentication_details": null,
  "external_3ds_authentication_attempted": false,
  "expires_on": "2025-10-23T12:29:08.730Z",
  "fingerprint": null,
  "browser_info": null,
  "payment_channel": null,
  "payment_method_id": null,
  "network_transaction_id": null,
  "payment_method_status": null,
  "updated": "2025-10-23T12:14:08.761Z",
  "split_payments": null,
  "frm_metadata": null,
  "extended_authorization_applied": null,
  "request_extended_authorization": null,
  "capture_before": null,
  "merchant_order_reference_id": null,
  "order_tax_amount": null,
  "connector_mandate_id": null,
  "card_discovery": null,
  "force_3ds_challenge": false,
  "force_3ds_challenge_trigger": false,
  "issuer_error_code": null,
  "issuer_error_message": null,
  "is_iframe_redirection_enabled": null,
  "whole_connector_response": null,
  "enable_partial_authorization": null,
  "enable_overcapture": null,
  "is_overcapture_enabled": null,
  "network_details": null,
  "is_stored_credential": null
}
```

# Step 2: Collect Payment Method Details

```curl
curl --request POST \
  --url http://localhost:8080/payments/{payment_id} \
  --header 'Content-Type: application/json' \
  --header 'api-key: <your-api-key>' \
  --data '{
    "payment_method": "card",
    "payment_method_type": "credit",
    "payment_method_data": {
      "card": {
        "card_number": "4242424242424242",
        "card_exp_month": "12",
        "card_exp_year": "26",
        "card_holder_name": "John Doe",
        "card_cvc": "123"
      }
    },
    "billing": {
      "address": {
        "line1": "123 Main Street",
        "city": "San Francisco",
        "state": "CA",
        "zip": "94111",
        "country": "US"
      },
      "email": "john.doe@example.com",
      "phone": {
        "number": "5551234567",
        "country_code": "+1"
      }
    }
  }'
```

Respone:

```json
{
  "payment_id": "pay_enQcjZk1vsmZ8r90qNuQ",
  "merchant_id": "merchant_1761156106",
  "status": "requires_confirmation",
  "amount": 754,
  "net_amount": 754,
  "shipping_cost": null,
  "amount_capturable": 754,
  "amount_received": null,
  "connector": null,
  "client_secret": "pay_enQcjZk1vsmZ8r90qNuQ_secret_l88yHxwuGcjrp4QfXAHv",
  "created": "2025-10-23T12:14:08.730Z",
  "currency": "USD",
  "customer_id": null,
  "customer": null,
  "description": null,
  "refunds": null,
  "disputes": null,
  "mandate_id": null,
  "mandate_data": null,
  "setup_future_usage": null,
  "off_session": null,
  "capture_on": null,
  "capture_method": null,
  "payment_method": "card",
  "payment_method_data": {
    "card": {
      "last4": "4242",
      "card_type": null,
      "card_network": null,
      "card_issuer": null,
      "card_issuing_country": null,
      "card_isin": "424242",
      "card_extended_bin": null,
      "card_exp_month": "12",
      "card_exp_year": "26",
      "card_holder_name": "John Doe",
      "payment_checks": null,
      "authentication_data": null
    },
    "billing": null
  },
  "payment_token": "token_QyFIQW2ndnb7ECvgHCzO",
  "shipping": null,
  "billing": {
    "address": {
      "city": "San Francisco",
      "country": "US",
      "line1": "123 Main Street",
      "line2": null,
      "line3": null,
      "zip": "94111",
      "state": "CA",
      "first_name": null,
      "last_name": null,
      "origin_zip": null
    },
    "phone": {
      "number": "5551234567",
      "country_code": "+1"
    },
    "email": "john.doe@example.com"
  },
  "order_details": null,
  "email": null,
  "name": null,
  "phone": null,
  "return_url": null,
  "authentication_type": null,
  "statement_descriptor_name": null,
  "statement_descriptor_suffix": null,
  "next_action": null,
  "cancellation_reason": null,
  "error_code": null,
  "error_message": null,
  "unified_code": null,
  "unified_message": null,
  "payment_experience": null,
  "payment_method_type": "credit",
  "connector_label": null,
  "business_country": null,
  "business_label": "default",
  "business_sub_label": null,
  "allowed_payment_method_types": null,
  "ephemeral_key": null,
  "manual_retry_allowed": null,
  "connector_transaction_id": null,
  "frm_message": null,
  "metadata": null,
  "connector_metadata": null,
  "feature_metadata": null,
  "reference_id": null,
  "payment_link": null,
  "profile_id": "pro_0vW6pCLXxel1wiVmsSIm",
  "surcharge_details": null,
  "attempt_count": 1,
  "merchant_decision": null,
  "merchant_connector_id": null,
  "incremental_authorization_allowed": null,
  "authorization_count": null,
  "incremental_authorizations": null,
  "external_authentication_details": null,
  "external_3ds_authentication_attempted": false,
  "expires_on": "2025-10-23T12:29:08.730Z",
  "fingerprint": null,
  "browser_info": null,
  "payment_channel": null,
  "payment_method_id": null,
  "network_transaction_id": null,
  "payment_method_status": null,
  "updated": "2025-10-23T12:19:07.496Z",
  "split_payments": null,
  "frm_metadata": null,
  "extended_authorization_applied": null,
  "request_extended_authorization": null,
  "capture_before": null,
  "merchant_order_reference_id": null,
  "order_tax_amount": null,
  "connector_mandate_id": null,
  "card_discovery": null,
  "force_3ds_challenge": false,
  "force_3ds_challenge_trigger": false,
  "issuer_error_code": null,
  "issuer_error_message": null,
  "is_iframe_redirection_enabled": null,
  "whole_connector_response": null,
  "enable_partial_authorization": null,
  "enable_overcapture": null,
  "is_overcapture_enabled": null,
  "network_details": null,
  "is_stored_credential": null
}
```

# Step 3: Confirm the Payment

```curl
curl --request POST \
  --url http://localhost:8080/payments/{payment_id}/confirm \
  --header 'Content-Type: application/json' \
  --header 'api-key: <your-api-key>' \
  --data '{
    "customer_acceptance": {
      "acceptance_type": "online",
      "accepted_at": "2024-01-15T10:05:00Z",
      "online": {
        "ip_address": "127.0.0.1",
        "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
      }
    }
  }'
```

Respone:

```json
{
  "payment_id": "pay_enQcjZk1vsmZ8r90qNuQ",
  "merchant_id": "merchant_1761156106",
  "status": "succeeded",
  "amount": 754,
  "net_amount": 754,
  "shipping_cost": null,
  "amount_capturable": 0,
  "amount_received": 754,
  "connector": "paypal_test",
  "client_secret": "pay_enQcjZk1vsmZ8r90qNuQ_secret_l88yHxwuGcjrp4QfXAHv",
  "created": "2025-10-23T12:14:08.730Z",
  "currency": "USD",
  "customer_id": null,
  "customer": null,
  "description": null,
  "refunds": null,
  "disputes": null,
  "mandate_id": null,
  "mandate_data": null,
  "setup_future_usage": null,
  "off_session": null,
  "capture_on": null,
  "capture_method": null,
  "payment_method": "card",
  "payment_method_data": {
    "card": {
      "last4": "4242",
      "card_type": null,
      "card_network": null,
      "card_issuer": null,
      "card_issuing_country": null,
      "card_isin": "424242",
      "card_extended_bin": null,
      "card_exp_month": "12",
      "card_exp_year": "26",
      "card_holder_name": "John Doe",
      "payment_checks": null,
      "authentication_data": null
    },
    "billing": null
  },
  "payment_token": "token_QyFIQW2ndnb7ECvgHCzO",
  "shipping": null,
  "billing": {
    "address": {
      "city": "San Francisco",
      "country": "US",
      "line1": "123 Main Street",
      "line2": null,
      "line3": null,
      "zip": "94111",
      "state": "CA",
      "first_name": null,
      "last_name": null,
      "origin_zip": null
    },
    "phone": {
      "number": "5551234567",
      "country_code": "+1"
    },
    "email": "john.doe@example.com"
  },
  "order_details": null,
  "email": null,
  "name": null,
  "phone": null,
  "return_url": null,
  "authentication_type": "no_three_ds",
  "statement_descriptor_name": null,
  "statement_descriptor_suffix": null,
  "next_action": null,
  "cancellation_reason": null,
  "error_code": null,
  "error_message": null,
  "unified_code": null,
  "unified_message": null,
  "payment_experience": null,
  "payment_method_type": "credit",
  "connector_label": null,
  "business_country": null,
  "business_label": "default",
  "business_sub_label": null,
  "allowed_payment_method_types": null,
  "ephemeral_key": null,
  "manual_retry_allowed": null,
  "connector_transaction_id": "pay_qrZVFDTe7D8LYlYxGvSS",
  "frm_message": null,
  "metadata": null,
  "connector_metadata": null,
  "feature_metadata": {
    "redirect_response": null,
    "search_tags": null,
    "apple_pay_recurring_details": null,
    "gateway_system": "direct"
  },
  "reference_id": null,
  "payment_link": null,
  "profile_id": "pro_0vW6pCLXxel1wiVmsSIm",
  "surcharge_details": null,
  "attempt_count": 1,
  "merchant_decision": null,
  "merchant_connector_id": "mca_fuTyAxKcwL4651NBCVjZ",
  "incremental_authorization_allowed": false,
  "authorization_count": null,
  "incremental_authorizations": null,
  "external_authentication_details": null,
  "external_3ds_authentication_attempted": false,
  "expires_on": "2025-10-23T12:29:08.730Z",
  "fingerprint": null,
  "browser_info": {
    "os_type": null,
    "referer": null,
    "language": null,
    "time_zone": null,
    "ip_address": "192.168.32.1",
    "os_version": null,
    "user_agent": null,
    "color_depth": null,
    "device_model": null,
    "java_enabled": null,
    "screen_width": null,
    "accept_header": null,
    "screen_height": null,
    "accept_language": "en",
    "java_script_enabled": null
  },
  "payment_channel": null,
  "payment_method_id": null,
  "network_transaction_id": null,
  "payment_method_status": null,
  "updated": "2025-10-23T12:21:30.637Z",
  "split_payments": null,
  "frm_metadata": null,
  "extended_authorization_applied": null,
  "request_extended_authorization": null,
  "capture_before": null,
  "merchant_order_reference_id": null,
  "order_tax_amount": null,
  "connector_mandate_id": null,
  "card_discovery": "manual",
  "force_3ds_challenge": false,
  "force_3ds_challenge_trigger": false,
  "issuer_error_code": null,
  "issuer_error_message": null,
  "is_iframe_redirection_enabled": null,
  "whole_connector_response": null,
  "enable_partial_authorization": null,
  "enable_overcapture": null,
  "is_overcapture_enabled": null,
  "network_details": null,
  "is_stored_credential": null
}
```
