# Release notes

<!-- do not remove -->

## 0.0.18

### Bug Fixes

- Propagate Caddy configuration errors instead of reporting missing paths ([#23](https://github.com/AnswerDotAI/fastcaddy/pull/23)), thanks to [@jph00](https://github.com/jph00)


## 0.0.17

### New Features

- Build host routes and configure a fallback for wildcard DNS challenges ([#22](https://github.com/AnswerDotAI/fastcaddy/pull/22)), thanks to [@jph00](https://github.com/jph00)


## 0.0.16

### New Features

- Create wildcard routes with their initial subroutes ([#21](https://github.com/AnswerDotAI/fastcaddy/pull/21)), thanks to [@jph00](https://github.com/jph00)


## 0.0.15

### Bug Fixes

- Stop treating Caddy ID lookup errors as missing routes ([#20](https://github.com/AnswerDotAI/fastcaddy/pull/20)), thanks to [@jph00](https://github.com/jph00)


## 0.0.14

### New Features

- Fix plain HTTP on port 443, replace routes in place, add rollback, and catch silent config mistakes ([#19](https://github.com/AnswerDotAI/fastcaddy/pull/19)), thanks to [@jph00](https://github.com/jph00)


## 0.0.13

### New Features

- Add sticky cookie load-balancing policy to `proxy_handler` and `add_reverse_proxy` with subroute fallback when combined with header ([#18](https://github.com/AnswerDotAI/fastcaddy/issues/18))


## 0.0.12

### New Features

- Add header-based sticky load balancing to `proxy_handler` and `add_reverse_proxy`, and accept multiple upstreams in `to_url` ([#17](https://github.com/AnswerDotAI/fastcaddy/issues/17))


## 0.0.11

### New Features

- Redesign API as a documented two-layer contract with recipes that are safe to re-run ([#15](https://github.com/AnswerDotAI/fastcaddy/issues/15))

## 0.0.10

### New Features

- Add on-demand TLS, schema search helpers, and subject filtering for ACME config ([#14](https://github.com/AnswerDotAI/fastcaddy/issues/14))


## 0.0.9

### New Features

- Add `encode` & `st_delay` args to reverse proxy functions ([#12](https://github.com/AnswerDotAI/fastcaddy/pull/12)), thanks to [@curtis-allan](https://github.com/curtis-allan)


## 0.0.8

### Bugs Squashed

- update `acme_path` var name ([#11](https://github.com/AnswerDotAI/fastcaddy/pull/11)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.0.7

### New Features

- Add `skip_install_trust` ([#10](https://github.com/AnswerDotAI/fastcaddy/issues/10))


## 0.0.5

### New Features

- Multiport and internal tls support ([#9](https://github.com/AnswerDotAI/fastcaddy/issues/9)), thanks to [@pydanny](https://github.com/pydanny)
- Improved pcfg error ([#8](https://github.com/AnswerDotAI/fastcaddy/pull/8)), thanks to [@pydanny](https://github.com/pydanny)


## 0.0.4

### New Features

- Work around caddy+chrome http 3 bug by disabling http 3 ([#7](https://github.com/AnswerDotAI/fastcaddy/issues/7))
- Modify `add_sub_reverse_proxy` to be multi-port ([#3](https://github.com/AnswerDotAI/fastcaddy/pull/3)), thanks to [@audreyfeldroy](https://github.com/audreyfeldroy)


## 0.0.3

### New Features

- Add wildcard domain support ([#2](https://github.com/AnswerDotAI/fastcaddy/issues/2))


## 0.0.2

- Initial release
