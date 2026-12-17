This is a discussion document. This doc is public so don't add sensitive data. Please leave notes with your suggestions.

# OpenID Federation Home Organization Picker (HOP) Flow proposal

Mihály Héder, GÉANT TI Incubator

<mihaly.heder@sztaki.hu>

## Acknowledgements

*To the members of the TI Incubator team, especially Marko Ivancic and Gabriel Zachmann. Thanks to every participant of the OIDFed discovery session at TIIME 2026. Thanks for the anonymous reviewers!*

## Motivation

This far every OpenID Federation Relying Party (RP) implementation created its own custom solution to let the user select their Home Organization OP. Clearly, standardization would be timely, to enable separation of RP and Home Organization Picker Service, but also to guide anyone who implements an RP on what to do with OP selection.

Moreover, in a typical deployment, OP selection is the first GUI element a user encounters. In many cases, it is also the only visible part of the RP stack itself. As a result, deployers will want this component to be well branded and provide a polished user experience. They may also want to apply their own caching strategies and even introduce custom business logic to display more than one authentication protocol or method. 

This points to a clear need for separation of concerns and modularization in RP deployments, without placing the burden of creating this UX entirely on the RP implementer. This separation in turn requires an agreed-upon communication protocol between the components.

Ideally, the same flow should be usable for both centralized home organization picker (such as SeamlessAccess, as seen in cycle 10) and local home organization picker.

## Prerequisites

**The RP MUST publish a claim in its metadata that contains its `initiate_login_uri` value.**

**This value is defined in the OpenID Connect Core 1.0 specification: [https://openid.net/specs/openid-connect-core-1_0.html#ThirdPartyInitiatedLogin](https://openid.net/specs/openid-connect-core-1_0.html#ThirdPartyInitiatedLogin)**

**This is where the user will be redirected after selecting an OP.**

**The home organization picker service endpoint has to be discovered out-of-band and configured in the RP. Therefore, the endpoint url path is not needed to be specified by this document. Moreover, the home organization picker service might offer multiple endpoints with different configuration.**

## Proposed happy flow

This document only offers proposals for the blue lines. The black lines are part of a presumed flow for understanding the entire picture, but these might get implemented in a different way.

![Home Organization Picker (HOP) flow](hop-flow.png)

## Steps of the flow

1.  *(presumed)* The user tries to visit the protected web endpoint. There is no current session at the web application. An OIDFed RP protects this endpoint which the user is redirected to.

2.  *(presumed)* The user visits the RP endpoint, which realizes that there is no valid user session. Home Organization Picker flow is triggered.

3.  **\[optional\] The RP endpoint redirects the user’s browser to the home organization picker service’s endpoint. In this document the step is titled *Outgoing call.* This step is optional because it is possible to create useful scenarios where the home organization picker flow is not initiated by the RP. It is not preventable that anyone creates and presents a clickable URL including the entity_id at any website; a URL which takes the user directly to the home organization picker without trying to log in at the RP first. However, if it is the RP that redirects the user to the home organization picker service it MUST do the following way**.

    - **A. The RP initiates the HTTP redirect.**

        - **a. The redirect created by the RP contains the `entity_id` URL parameter that MUST contain the RP’s own entityId.**

        - **b. The redirect MAY contain an optional `hint` parameter for OP hinting**

        - **c. The redirect MAY contain an optional `target_link_uri` parameter, which MUST be sent back by the picker verbatim.**

            - **I. This allows the RP to know where to redirect the user after successful login, without maintaining a session**

        - **d. The redirect is sent to the hop endpoint of the home organization picker service.**

            Example:

            ```http
            HTTP/1.1 302 Found
            Location: https://hop.example.com/hop?entity_id=<RP Entity Identifier>
            ```

    - **B. The user’s browser executes the redirect.**

4.  Return to the RP

    - **A. The home organization picker service MAY verify that it trusts the RP. While the picker service is not an entity in the OpenID federation it has to have a configuration on what RPs to trust and what not to trust. It MAY use a local static list for that, or MAY use a resolver or MAY rely on a Trust Anchor. Other methods are also permissible - the purpose of this verification is that the home organization picker cannot be used as open redirect service that enables malicious actors to trigger the home organization picker service to query arbitrary domains.**

    - **B. The home organization picker service endpoint generates a list of presented OPs. The picker service builds a list of OPs and presents these to the user. The hop service uses its own logic to filter, order and present the list, possibly based on conditionals, such as the `entity_id` or other factors. If an OP `hint` matches one of the OPs in the constructed list, it MUST be promoted to the default choice.** This specification does not define a behavior for the case where only one OP is available. Depending on the deployers' needs, it may still be important to show the list of one item, while in other cases the user MAY be automatically redirected to the one available OP.

    - **C. The picker service looks up the metadata of the RP and retrieves from it the `initiate_login_uri`. This value is used to construct the link for the return call (see below at step 4D).**

    - **D. The user selects the OP. The selection is either in the form of a click on a URL or results in a redirect by the hop service, achieving the same effect. The URI follows the third party initiated login scheme: [https://openid.net/specs/openid-connect-core-1_0.html#ThirdPartyInitiatedLogin](https://openid.net/specs/openid-connect-core-1_0.html#ThirdPartyInitiatedLogin)**

      Scheme:

      ```text
      <initiate_login_uri of the RP>?iss=<selected OP ID>
      ```

      Example:

      ```text
      https://rp.example.com/login?iss=op.example.com
      ```

      **All the optional parameters should be handled as the OpenID Connect Core ThirdPartyInitiatedLogin specification states. If the hop service received a `target_link_uri` in step 2a) it must be returned without modification.**

5.  The flow continues as normal in an OIDC login, verifying the trust to the selected OP. The role of the Home Oganization Picker ends before this step.
