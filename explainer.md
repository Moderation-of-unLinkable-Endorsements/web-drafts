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
    - [Anchor-Moderator context separation](#anchor-moderator-context-separation)
      - [Minimum anchor set coverage](#minimum-anchor-set-coverage)
      - [Hold back of anonymous token presentations](#hold-back-of-anonymous-token-presentations)
      - [Minimum endorsement lifetimes](#minimum-endorsement-lifetimes)
    - [Moderator-Moderator context separation](#moderator-moderator-context-separation)
      - [Lock observed anonymous tokens for some time, per context](#lock-observed-anonymous-tokens-for-some-time-per-context)
      - [Limit total anonymous token read frequency, per context](#limit-total-anonymous-token-read-frequency-per-context)
      - [Use globally consistent Moderator presentation parameters](#use-globally-consistent-moderator-presentation-parameters)
      - [Initial value of anonymous tokens must be uniform](#initial-value-of-anonymous-tokens-must-be-uniform)
    - [Limited information accumulation](#limited-information-accumulation)
      - [Rate-limited anchor set changes, moderator changes, and anonymous token uses](#rate-limited-anchor-set-changes-moderator-changes-and-anonymous-token-uses)
      - [User activation to use an anonymous token](#user-activation-to-use-an-anonymous-token)
    - [Anchor-Anchor context separation](#anchor-anchor-context-separation)
      - [Anchor endorsement is a write-only operation](#anchor-endorsement-is-a-write-only-operation)
    - [Openness of the Web](#openness-of-the-web)
      - [To count for coverage, an anchor must be open](#to-count-for-coverage-an-anchor-must-be-open)
      - [High anchor set coverage threshold](#high-anchor-set-coverage-threshold)
      - [Anchor hold backs](#anchor-hold-backs)
    - [Anchor quality](#anchor-quality)
      - [Feedback mechanism](#feedback-mechanism)
- [Alternatives Considered](#alternatives-considered)
  - [Various Privacy Pass schemes](#various-privacy-pass-schemes)
  - [Zero Web Surface](#zero-web-surface)
  - [JavaScript API](#javascript-api)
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
client and the set of N anchors a moderator may use is restricted, as
[discussed](#minimum-anchor-set-coverage)
[below](#to-count-for-coverage-an-anchor-must-be-open).
2. _Anonymous Tokens_: A moderator has access to a set of unsigned integers,
shared across privacy boundaries. However, the moderator cannot read the state
directly, instead being constrained to requesting and receiving proofs that
any of the integers are over a given value and adding a given value to it.
The frequency of proof access is also restricted, as discussed
[below](#moderator-moderator-context-separation).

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
though the work there isn't yet final. The
[MOLE Anchor Protocol](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-authors-mole-anchor-protocol.html)
and
[MOLE Moderator Protocol](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-authors-mole-moderator-protocol.html)
describe the messages the client sends at the network level.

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
Endorsement Issuance](https://moderation-of-unlinkable-endorsements.github.io/internet-drafts/draft-authors-mole-anchor-protocol.html#name-endorsement-issuance).
The `load` event fires once the user agent holds an endorsement from this
anchor; `error` fires if the grant exchange fails.

> [!IMPORTANT]
> To prevent a site from learning about a user agent's standing with the Anchor via these
> load events, `link rel="client-endorsement"` must not reference a cross-origin resource nor
> follow cross-origin redirects.

> [!IMPORTANT]
> A user agent must not change whether it performs the issuance flow based on the state of its store
> of anchor endorsements; this would risk providing a side-channel through which an anchor could learn
> about the user's browsing habits.

Cross-site anchor endorsement resources should not to rely upon unrestricted
cookies access while endorsing their clients, as this may cause failures on
browsers that place restrictions on third-party cookies.

### as a Moderator

The HTTP transport is defined such that _any_ request can initiate a request to
a third-party moderator. This is a bit too flexible because of restrictions we
place on sites, discussed [below](#limited-information-accumulation). Instead,
we only allow requests initiated in same-origin contexts, or where a new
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
the token update and not repeating the successful request.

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
This section is split by what property we are trying to provide, enumerating
the restrictions we will add to preserve it and motivating attacks for those
restrictions.

#### Anchor-Moderator context separation

When a moderator issues an anonymous token, it may gain knowledge
about the client's endorsements. The cryptography used restricts this to
knowledge that 1-of-N anchors endorsed the client. However, the moderator
decides that set of N anchors. Therefore, we must still be careful to not leak
too much information to the moderator about what Anchors have endorsed our
client.

##### Minimum anchor set coverage

Consider an anchor set that only has a single user with an endorsement.
If the client proves that they have an endorsement from that anchor set, then
they have fully deanonymized the user. This information could be
combined with other fingerprintable information such as the user agent string.
So a client could be one of many with an endorsement, but its other observable
features could still render it much less anonymous. Clients will have to
restrict the anchor sets such that an endorsement by that set does not reveal
too much information about the user. The details of this restriction are left
for clients to agree to later, however a majority of users with more than one
supported endorsement, based upon telemetry, would be a reasonable place to
start discussion.

##### Hold back of anonymous token presentations

If an anchor set covers 99.9% of clients, then being unable to present an
endorsement from that set is highly identifying. To mitigate this, clients will
hold back a small fraction, say 5%, of moderator contexts as being unable to
use anonymous tokens.

##### Minimum endorsement lifetimes

If a moderator and anchor collaborated, they could use endorsement with very
short lifetimes and their redemption to create anonymous tokens as a channel to
communicate across origins. Rapidly repeating this becomes a cross-site leak of
data. To mitigate this, we can set endorsement lifetimes to a minimum
value, on the order of days.

#### Moderator-Moderator context separation

Similar to endorsements, the anonymous token state is information that is
designed to cross information boundaries in the browser. While the
presentations themselves can not be linked between contexts, observation that
an available value is over a threshold does leak information.

##### Lock observed anonymous tokens for some time, per context

Consider a moderator that stores a unique value in every anonymous token. They
could then test if the value is over every possible value, descending. Once
they reach the client's value they stop since they know the precise client they
are seeing. The client will have to lock each anonymous token that is tested
for some amount of time, e.g. a day. A token has been tested if it is
presented, it is the largest available during a failed presentation, or it is
not available during a presentation because it is in the midst of a transaction
in another context.

##### Limit total anonymous token read frequency, per context

Consider a moderator that gives a different number of anonymous tokens to each
client. Then, on each new site, the moderator has the client present all of its
anonymous tokens until they fail because they have been locked. A client will
have to restrict the rate of presentations allowed to a reasonable rate,
e.g. no more than 5 per day. Alternatively, we could require the moderator
offer a consistent number of anonymous tokens to its clients.

##### Use globally consistent Moderator presentation parameters

A moderator could offer each client different configurations, e.g. key
material, to create uniquely identifying information that is outside of the
anonymous token itself, but is presented alongside it. To mitigate this,
clients will have to ensure any parameters visible at the time of presentation
must be consistent with other clients. This can be accomplished with gossip or
a consistency mirror.

##### Initial value of anonymous tokens must be uniform

A moderator could single out a particular user or discriminate between classes
of user by providing wildly different initial values to their anonymous tokens.
To mitigate this, we would require a globally consistent initial value,
stored alongside the presentation parameters.

#### Limited information accumulation

The mitigations above are not perfect and leak information across contexts.
Again, this is necessary for the feature to function at all. However, we still
want to minimize the speed at which this information can be accumulated.
Without a limit, bits accumulate into unique identifiers quickly.

##### Rate-limited anchor set changes, moderator changes, and anonymous token uses

An abusive moderator could constantly demand presentations from different
anchor sets to gain more information about the client. An abusive site could
rotate between several moderators quickly to accumulate information between
them.

There are two key cross-site information flows that occur: that the user is in
a particular anchor set at a given time and that they have an anonymous token
over a threshold value. We discussed over-frequent use of anonymous tokens
above, but clients can also unilaterally refuse over-frequent moderator
changes and anchor set changes by a given moderator. The precise selection of
this value is a trade-off between the client's privacy and the moderators'
agility.

##### User activation to use an anonymous token

A common method of tracking on the Web is "bounce-tracking" in which a user is
rapidly navigated through different top-level websites that exchange
unpartitioned information between the sites using link decoration, all without
the user's involvement or awareness. Bits from this feature could certainly be
included.

To prevent this, we suggest that the user agent gate access to the API on
something like user activation, but one that carries across page
navigations. This has its own problems and is tracked in
[an open issue](https://github.com/Moderation-of-unLinkable-Endorsements/web-drafts/issues/1),
but there is a reasonable path forward tracking navigations initiated with
transient activation.

#### Anchor-Anchor context separation

While we can't be perfect about other context separation, we can do well
preventing an anchor from sharing information between contexts with itself.

##### Anchor endorsement is a write-only operation

Consider an anchor that is embedded in several different contexts. It could
leak across contexts that the client is logged in in one of them if endorsement
behaved differently when the user is or is not already endorsed. To stop this,
the client reveals nothing about the state of the anchor's endorsement when an
endorsement is called for.

#### Openness of the Web

A key non-goal of this feature is to create a more closed Web. We do not want
users with open hardware or that do not have a particular account to be shut
out of the Web. Nor do we want to enable other forms of discrimination among
users by websites. This is one of the largest challenges of this work, and our
designs here will have to be informed by discussions at the IETF in the MOLE
working group. Like [anchor set coverage](#minimum-anchor-set-coverage), the
details of this restriction are also left open for clients to agree upon later.

##### To count for coverage, an anchor must be open

One can imagine that an anchor would only endorse a user if they conduct some
hardware attestation that the client software is authentic. Then, if that
anchor were a large part of an anchor set's coverage guarantees, that anchor
set would be an effective way to share attestation information across contexts.

To mitigate this, the coverage of an anchor set must only be computed with
anchors for which endorsements are ubiquitous and available to the
public on a non-discriminatory basis

##### High anchor set coverage threshold

Additionally, one could imagine a malicious moderator trying to reveal
something about the user, like a political affiliation. They would select
anchors whose endorsements suggest the client has a particular political
leaning, like news sites endorsing subscribers. To reduce the utility for
this discrimination, clients should set their anchor set coverage requirement
in two ways. First, that the coverage requirements are calculated only using
anchors that meet openness requirements. Second, there are sufficiently many
people covered the base requirement that potentially discriminated classes
over-represented by any anchors will not make up a majority if combined with a
valid nondiscriminatory set.

##### Anchor hold backs

Clients may also principally eliminate a reliance on a single anchor by any
moderator by probabilistically holding back anchors from each moderator. The
client would just fail to store some fraction of the anchors that endorse it.
This makes MOLE flawed for use as access control based on a particular anchor
and incentivizes moderators using larger anchor sets. This is a complimentary
mechanism to [moderator presentation hold backs](#hold-back-of-anonymous-token-presentations).

#### Anchor quality

The value of these anonymous tokens is dependent on their scarcity, which is
rooted in the anchors. One anchor endorsing every abusive client on the web
devalues the anonymous tokens that exist.

##### Feedback mechanism

When picking an anchor set, a moderator faces a tough choice. It may
understand each anchor's advertised semantics, but be unable to compare their
efficacy at determining whether traffic is trustworthy. Because anchors are
indistinguishable to the moderator at time of use, the moderator's confidence
in its anchor set is bounded by the set's weakest link. It is therefore
important for a moderator to gain insight into which anchors were used at the
issuance of the most misbehaving anonymous tokens.

There are two possible paths forward. The first is to exploit the flexibility
already allowed in the anchor set: by rotating between different sets as an
experiment, the moderator can determine which anchors' endorsements correlate
with the most abuse. It can either use the example
2-sets-per-client-per-6-months allowance above to segment users into experiment
groups. Alternatively, some sort of privacy preserving analytics could be used.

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
third-party resources and allow the website itself to initiate endorsement when
it believes the user is worthy of that endorsement.

### JavaScript API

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
