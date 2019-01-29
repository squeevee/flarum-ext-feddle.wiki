# This project

- [Short-term trajectory](https://github.com/squeevee/flarum-ext-feddle/wiki/Short-term-trajectory) (In anticipation of a roadmap)
- [Thread about this project on Flarum support forum](https://discuss.flarum.org/d/18668-feddle-fediverse-integration-for-flarum)

# Flarum

Feddle is an extension for [Flarum](https://flarum.org/), which is a simple and flexible (also very pretty) forum platform in PHP and JavaScript. It's currently in Beta, with a very active development community.

**(Note: Flarum recently released Beta 8, which breaks a lot of previous workflow. Up-to-date documentation is currently a little hard to come by)**

- [Installation instructions](https://flarum.org/docs/install.html)
- [Guide for developing Flarum extensions](https://flarum.org/docs/extend/)
- [Official support community](https://discuss.flarum.org/) (which runs on Flarum)
- [API documentation](https://api.flarum.redevs.org/)
  - [PHP Beta 8](https://api.flarum.redevs.org/php/v0.1.0-beta.8/index.html)
  - [JavaScript Beta 8](https://api.flarum.redevs.org/js/v0.1.0-beta.8/index.html)
- [Flarum source code](https://github.com/flarum/)
  - [flarum/core](https://github.com/flarum/core)

# Resources

## ActivityPub
- [Official ActivityPub GitHub](https://github.com/w3c/activitypub), for discussion of the standard via the issue tracker. Also available via #social IRC on irc.w3c.org (logs at https://chat.indieweb.org/social)
- [activitypub.rocks](https://activitypub.rocks), general information about the protocol
  - [compatibility test suite](http://test.activitypub.rocks)
  - [reports from implementing projects](https://activitypub.rocks/implementation-report/)
- [Mastodon's ActivityPub Guide](https://blog.joinmastodon.org/2018/06/how-to-implement-a-basic-activitypub-server/) (i.e., unofficial interoperating specs -- see also Mastodon's listing under the activitypub.rocks implementation reports)
- [the-federation.info](https://the-federation.info/), statistics about federated social media projects including ActivityPub

## Mastodon

- Installation
  - [Development guide](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Development-guide.md)
  - [Production guide](https://github.com/tootsuite/documentation/blob/master/Running-Mastodon/Production-guide.md) (referenced by development guide)
- Relevant open issues
  - TODO

## Standards

- [ActivityPub W3C Recommendation](https://www.w3.org/TR/activitypub/)
- [Activity Streams 2.0 W3C Recommendation](https://www.w3.org/TR/activitystreams-core/)
- [Activity Vocabulary W3C Recommendation](https://www.w3.org/TR/activitystreams-vocabulary/)
- [JSON-LD 1.0 W3C Recommendation](https://www.w3.org/TR/json-ld/)
- [RFC 7033](https://tools.ietf.org/html/rfc7033) (Specification draft for WebFinger)
- [DiscussionForumPosting](https://schema.org/DiscussionForumPosting) (schema.org vocabulary, **not** an official ActivityStreams extension)

# Other ActivityPub Projects

These may be useful to us as references

## PHP

- General purpose libraries
  - [pterotype-project/activitypub-php](https://github.com/pterotype-project/activitypub-php) (dependency)
  - [friendica/php-json-ld](https://git.friendi.ca/friendica/php-json-ld) (dependency)
  - [landrok/activitypub](https://github.com/landrok/activitypub) ([see also](https://github.com/pterotype-project/activitypub-php/issues/1#issuecomment-454494175))
  - [dansup/php-activitypub](https://github.com/dansup/php-activitypub)
- ActivityPub plugins/extensions for existing platforms
  - [ActivityPub Plugin for GNU Social](https://git.gnu.io/dansup/ActivityPub/tree/dev)
  - [Pterotype](https://github.com/pterotype-project/pterotype), plugin for WordPress
  - [pfferle/wordpress-activitypub](https://github.com/pfefferle/wordpress-activitypub/), plugin for WordPress
    - [pfferle/wordpress-webfinger](https://github.com/pfefferle/wordpress-activitypub/), related plugin for WordPress
- Full platforms with native ActivityPub support
  - [Friendica](https://github.com/friendica/friendica)
  - [HubZilla](https://framagit.org/hubzilla/core), which includes a forum feature
- [GNU Social](https://git.gnu.io/gnu/gnu-social) is in the process of implementing ActivityPub, but it also offers a forum feature which is interoperable with HubZilla's

## Other langauges

- [Mastodon](https://github.com/tootsuite/mastodon)
- [Microblog.pub](https://github.com/tsileo/microblog.pub), a very lightweight ActivityPub microblogging platform

# Misc

- [Doctrine ORM Docs](https://www.doctrine-project.org/projects/doctrine-orm/en/2.6/index.html), underlying tool used by ActivityPub-PHP for data access, and necessary for us to mess with sometimes
- [ngrok](https://ngrok.com/), useful for testing Flarum/Feddle against federation "in the wild" and the ActivityPub test suite