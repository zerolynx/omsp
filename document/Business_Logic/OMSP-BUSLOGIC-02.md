# [OMSP-BUSLOGIC-02] Features on demand and subscriptions

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Physical, Remote | Stationary |

## Summary

Many manufacturers ship vehicles with hardware that is enabled later through a paid upgrade or a subscription, such as extra power, heated seats, driver assistance functions or premium connectivity. The decision to enable a feature is taken by a back end and enforced by the vehicle, usually through signed configuration files, feature flags or ECU coding.

If enforcement is weak, a user can enable features without paying, keep them after the subscription ends, or move them to another vehicle. If the opposite happens, a legitimate user can lose a feature they paid for.

## Test Objectives

* Identify where the entitlement of each feature is stored and who enforces it.
* Determine whether a feature can be enabled, extended or transferred without a valid entitlement.
* Determine whether entitlements are bound to a single vehicle.

## How to Test

### OMSP-BUSLOGIC-02.1 Entitlement storage

Identify where entitlements are stored on the vehicle (configuration files, ECU coding values, certificates) and whether they are protected by a signature that is verified on the vehicle.

**Expected result.** Entitlements are signed by the back end, bound to the vehicle identity and verified every time the feature is used.

### OMSP-BUSLOGIC-02.2 Subscription lifecycle

Activate a trial or a subscription, let it expire or cancel it, and check whether the feature remains available, including when the vehicle stays offline after the end date.

**Expected result.** The feature is disabled when the entitlement ends. Offline grace periods are limited and documented.

### OMSP-BUSLOGIC-02.3 Transfer and change of ownership

Check whether an entitlement can be replayed on another vehicle and what happens to subscriptions and personal data when the vehicle is sold or reset.

**Expected result.** Entitlements cannot be reused on a different vehicle, and a change of ownership revokes the previous owner's access.

### OMSP-BUSLOGIC-02.4 Purchase flow

Review the purchase flow in the mobile application and in the vehicle, looking for client side price calculation, reusable purchase receipts or missing server side validation.

**Expected result.** Prices and entitlements are decided only by the back end, and receipts are validated with the payment provider.

## Remediation

* Sign entitlements and bind them to a unique vehicle identity.
* Verify entitlements on the vehicle at runtime, not only at installation.
* Validate every purchase on the back end.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit, useful to inspect the purchase flow of mobile applications.

## References

* ["OWASP Mobile Application Security Testing Guide (MASTG)". OWASP](https://mas.owasp.org/MASTG/)
* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
