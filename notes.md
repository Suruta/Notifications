- producer sends event to mq (message queue) it will go to email queue and push queue
- message queue per channel (push, in-app, email, sms)
- idempotency key to catch crash after send, so we don't send second time
- crash after assigning idempotency key, so we send at least one time

