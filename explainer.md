# Moderated Endorsements

## Authors

- Benjamin VanderSloot (Mozilla)
- Erica Kovac (Google)

## Participate

- [Issue tracker](https://github.com/Moderation-of-unLinkable-Endorsements/web-drafts/issues)

## Table of Contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Introduction](#introduction)
  - [Non-goals](#non-goals)
  - [MOLE Dependency](#mole-dependency)
- [How to hold it](#how-to-hold-it)
  - [as an Anchor](#as-an-anchor)
  - [as a Moderator](#as-a-moderator)
  - [Constraints](#constraints)
    - [What the cryptography gives us](#what-the-cryptography-gives-us)
    - [Moderator restrictions](#moderator-restrictions)
    - [Anchor set policies](#anchor-set-policies)
    - [Randomly injected failure](#randomly-injected-failure)
    - [Anchor semantics](#anchor-semantics)
    - [Partitioning, or the lack thereof](#partitioning-or-the-lack-thereof)
    - [Feedback about anchors](#feedback-about-anchors)
    - [Navigational tracking](#navigational-tracking)
    - [Embedded content, workers, and miscellania](#embedded-content-workers-and-miscellania)
- [Alternatives Considered](#alternatives-considered)
  - [Various Privacy Pass schemes](#various-privacy-pass-schemes)
  - [Zero Web Surface](#zero-web-surface)
  - [Javascript API](#javascript-api)
- [Accessibility, Internationalization, Privacy, and Security Considerations](#accessibility-internationalization-privacy-and-security-considerations)
- [Stakeholder Feedback](#stakeholder-feedback)
- [Acknowledgments](#acknowledgments)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction

Websites have few options at hand to limit abusive or high-volume traffic and
none of them are very good. Tracking users across the web based on apparent
fingerprint is a violation of their privacy. CAPTCHAs introduce a friction to
many visitors to a site, particularly to users that use privacy-enhancing user
agents. Client integrity checks close off the Web to many users.

This work proposes a new option: Moderated Endorsements. This proposal is the
user agent deployment of emerging work at the IETF,
[MOLE](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/),
which is an attempt to solve the
[PACT problem statement](https://github.com/antifraudcg/proposals/issues/22),
from the W3C Anti-Fraud CG.

Moderated Endorsements provide anti-abuse providers, which we will call
_moderators_, two tools to be used in concert

1. _Endorsements_: Any site may endorse a client. However, the moderator may
only redeem an endorsement as a proof that 1-of-N anchors has endorsed the
client and the set of N anchors a moderator may use is restricted, as discussed
[below](#anchor-set-policies).
2. _Anonymous Tokens_: A moderator has access to a single unsigned integer,
shared across privacy boundaries. However, the moderator cannot read the state
directly, instead being constrained to requesting and receiving proofs that it
is over a given value and adding a given value to it. The frequency of proof
access is also restricted, as discussed [below](#moderator-restrictions).

This is inarguably a weakening of the Web's privacy model. However, it is done
in a constrained manner as a harm-reduction strategy to support the user's
experience while browsing with stronger privacy enhancing tools, like VPNs,
ephemeral browsing sessions, and anti-fingerprinting techniques. And it does
this while maintaining an open anti-abuse ecosystem.

### Non-goals

This proposal looks to create an effective cross-site signal for use
by sites to help detect abuse. This isn't the hard part of this design. The
hard part is not creating second- or third-order effects that make the Web
worse.

The aim of this work is to **not**:

- Create a load-bearing requirement to have an account at one of a few
  particular website to browse the Web
- Allow any new exchange of information from the OS to the website
- Incentivize more centralization than already exists in anti-abuse providers
- Create a new vector for cross-site tracking

### MOLE Dependency

This approach builds on the
[MOLE Architecture](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-jms-mole-architecture.html),
though the work there isn't yet final. Its
[HTTP transport](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-jms-mole-http-transport.html)
describes the messages the client sends at the network level.

This explainer describes a particular deployment of MOLE, with constraints to
suit the open Web, and layers on top of the HTTP transport to describing how
the network requests are initiated by a website.

## How to hold it

There are two different roles a site can take while interacting with this
feature: anchor or moderator.

### as an Anchor

The anchor's only action is to endorse the client. That means including this in
its `<head>`:

```html
<link rel="client-endorsement" href="/mole/api/endorse">
```

This fires off a request to the provided link that will participate in a [MOLE
HTTP Grant](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-jms-mole-http-transport.html#name-grant).
The `load` event fires once the user agent holds an endorsement from this
anchor; `error` fires if the grant exchange fails.

Cross-site anchor endorsement resources should not to rely upon unrestricted
cookies access while endorsing their clients, as this may cause failures on
browsers that place restrictions on third-party cookies.

### as a Moderator

The HTTP transport is defined such that _any_ request can initiate a request to
a third-party moderator. This is a bit too flexible because of restrictions we
place on sites, discussed [below](#anchor-set-policies). Instead, we only allow
requests initiated in same-origin contexts, or where a new
[policy-controlled feature](https://w3c.github.io/webappsec-permissions-policy/#features)
"moderated-endorsement" is used to opt-in. This check applies to the context
that initiated the request, not to the request's URL, so a permitted context
may still use a moderator hosted on a third-party origin. When a site wants to
use a moderator, it simply sends the correct headers from the server to
initiate the
[MOLE HTTP Presentation](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-jms-mole-http-transport.html#name-presentation).
No client-side changes are necessary.

When the server issues a challenge on a `401` response, it is answered before
the response is delivered by repeating the request with a presentation. A
challenge on other responses are performed asynchronously. The response is
delivered as usual, and the user agent performs the presentation, processing
the credential update and not repeating the successful request.

If the site wants to enable an iframe to use
a moderator, it may do so by adding the appropriate permission policy to the
frame, like so:

```html
<iframe allow="moderated-endorsement 'src'" src="https://example.com/embed">
</iframe>
```

The site may also declare which moderator it will use, so that unauthorized
moderation attempts will fail. This can be done with a different tag in the
`<head>`:

```html
<link rel="endorsement-moderator" href="/mole/api/redeem">
```

The hardest part of using Moderated Endorsements will be dealing with the
constraints we place on the system to preserve the user's privacy and
facilitate openness. Moderators should fear each of these constraints as
a bit of a sharp edge.

### Constraints

Now, the hard part: constraining the system to meet our non-goal requirements.

#### What the cryptography gives us

Fortunately, MOLE builds on cryptography that gives us useful privacy
properties to build on.

First, presentations of a credential are unlinkable to their past updates. For
our deployment, this means that if the only information crossing a boundary is
a presentation from the user agent, then the moderator does not learn where
that credential has been used before.

Second, when a client provides a proof of an anchor's endorsement to a
moderator, the moderator does not learn which anchor endorsed the client. It
only learns that one of the anchors in the set it advertised to the client
did.

#### Moderator restrictions

<!-- TODO: we must also talk about how frequently the site can get a proof -->
<!-- TODO: we must also talk about locking observed state across sites -->

Each Site should be restricted to some small number of moderators.
This prevents a site from using the states of several credentials as a
high-entropy cross-site tracking signal. This allows Sites to test
compare the effectiveness of multiple moderators. If a clean break is
necessary, for instance if a moderator discontinues service, the Site may
reset its storage using the `Clear-Site-Data` header in order to use a
different moderator.

This restriction is necessary even if multiple moderators use the same set of
anchors; if one of the moderators is only used on one other site, the
presence of a credential from that moderator would let the site operator
know that the user has visited that other site. With a sufficient number of
moderators, a malicious network of colluding sites could identify a user.

This limitation may be handled differently by distinct user agents, or as
a user preference, with the caveat that it may lead to the user being
presented with more CAPTCHA or similar challenges on sites which expect more
moderator signals to be available.

#### Anchor set policies

Each moderator picks which anchors it roots a client's reputation in. The
composition of this set is critical to the privacy and centralization
properties of the system. A few user-agent-enforced rules help guide it to an
acceptable state. The numbers below are reasonable starting points and would
require careful consideration.

First, at least 50% of user agents must hold endorsements from more than one
anchor in the set. This ensures that the system does not rely on a single
anchor, and that holding an endorsement from the set does not reliably reveal
an endorsement from any particular anchor.

Second, a moderator must present each client with at most 2 different anchor
sets within any 6-month period. This allows iteration and experimentation
without rapidly accruing information about each user's endorsements.

#### Randomly injected failure

This system should not be relied upon as the sole signal of user quality.
Moreover, users who lack endorsements from an extremely popular anchor should
not be easy to identify. To those ends, user agents should withhold an
anchor's endorsement from a site with a small probability, e.g. 5%. Together
with the anchor set policies, this lets us compute differential privacy
guarantees for the information a site gains about a user's endorsement or
non-endorsement by any given anchor.

#### Anchor semantics

The semantics assigned to an anchor's endorsement are beyond the control of
this API's design. We expect them to converge on something like "non-abusive
account," but that is purely a prediction. However, any use of an endorsement
that is gated behind device attestation must be treated as abusive, and the
corresponding anchor must be blocked by user agents. Without this collective
action, this API could become a vector for significantly reducing the friction
to device attestation across the Web, in direct violation of the non-goals
above.

#### Partitioning, or the lack thereof

A key piece of Moderated Endorsements is that credential and endorsement state
is not partitioned by top-level site. This is what lets the constrained signal
we have constructed flow between sites, and is precisely the point of the
design: to provide just enough information between sites that they do not
resort to more invasive and persistent mechanisms.

A side effect is that when a moderator is shared by multiple sites, all of
those sites must follow the policy established by that moderator for the
system to work. A moderator must therefore exercise control over which sites
use it and how.

#### Feedback about anchors

When picking an anchor set, a moderator faces a tough choice. It may
understand each anchor's advertised semantics, but be unable to compare their
efficacy at determining whether traffic is trustworthy. Because anchors are
indistinguishable to the moderator at time of use, the moderator's confidence
in its anchor set is bounded by the set's weakest link. It is therefore
important for a moderator to gain insight into which anchors were used at the
issuance of the most misbehaving credentials.

There are two possible paths forward. The first is to exploit the flexibility
already allowed in the anchor set: by rotating between different sets as an
experiment, the moderator can determine which anchors' endorsements correlate
with the most abuse. It can either use the 2-sets-per-client-per-6-months
allowance above, or segment users into experiment groups. Alternatively, the
MOLE architecture draft mentions integrating a privacy-preserving measurement
technique.

#### Navigational tracking

Many of the restrictions above are about constraining what a single site can
learn about a user agent. Sites often work together to aggregate information
about a user, particularly as the user navigates between sites. As presented
so far, a single site could bounce a user through several pages on different
sites, gather each moderator's signal, append it to the URL at each hop, and
finally deliver the user to their intended destination.

To prevent this, we suggest that the user agent gate access to the API on
something like user activation, but one that carries across page
navigations. This has its own problems and is tracked in
[an open issue](https://github.com/Moderation-of-unLinkable-Endorsements/web-drafts/issues/1).

#### Embedded content, workers, and miscellania

Moderated Endorsements share a finite resource at the top window's Site: the
choice of moderator. To prevent frames from making that choice on behalf of
the rest of the site without permission, Moderated Endorsements should be a
policy-controlled feature with a default of `self`.

Similarly, because the feature is tied to a top-level window, it seems safest
to expose the JavaScript API in windows only.

Not-fully-active windows, windows whose top-level has an opaque origin,
insecure contexts, and the other usual caveats should all apply, disabling
Moderated Endorsements in those cases.

## Alternatives Considered

### Various Privacy Pass schemes

[Private Access Tokens](https://datatracker.ietf.org/doc/html/draft-private-access-tokens)
are a deployment of Privacy Pass in which the attester is the hardware provider
(in practice, Apple). This does not meet our bar for an open solution that all
clients could implement.

[Private State Tokens](https://github.com/WICG/trust-token-api) are a
deployment of Privacy Pass where any site may act as the attester. While
somewhat open, this still allows sites to easily build a dependency on a single
gatekeeper. User privacy is also negatively impacted.

[Private Verification Tokens](https://github.com/explainers-by-googlers/private-verification-tokens)
attempt to tackle a much smaller scope of the first few loads in an ephemeral
browsing session. This is much less impact than is available to this API.

### Zero Web Surface

One may wonder why have a web surface at all! Well, the few bits we've added
make it possible for a site to control who its moderator is while still loading
third-party resources and allow the website itself to initiate enorsement when
it believes the user is worthy of that endorsement.

### Javascript API

One may also wonder why we bother with this HTML nonsense when we have script
APIs to create. Well, the link-tag-as-control allows the site to lock the
moderator before fetching any resources, even before the script context spins
up. The endorsement half was simply created to match.

## Accessibility, Internationalization, Privacy, and Security Considerations

There are no accessibility or internationalization concerns that we can sense.

This API is designed to allow a cross site leak, which has security and privacy
implications. We discuss precisely how that leak is limited in the
[Constraints](#constraints) section.

## Stakeholder Feedback

If you wish to provide feedback, support, or disapproval, please
[file an issue](https://github.com/Moderation-of-unLinkable-Endorsements/web-drafts/issues/new).

## Acknowledgments

Thank you to all of the folks working on MOLE at the IETF and the kind folks
that built `<link rel="prefetch">` and the Permissions Policy.
