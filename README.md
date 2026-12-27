# Debrify Lite — persistent build and dependency cache

Debrify Lite modifies AGPL-3.0 Debrify. Upstream: https://github.com/varunsalian/debrify

Exact source revision: a8dfae25fc1d5b45ed700baea7e0164ef99f127d

Corresponding source: the exact upstream revision plus torbox-cache.patch. See LICENSE and .github/workflows/build.yml for the complete build procedure.

To reconstruct the modified application from these source inputs:

```sh
git clone https://github.com/varunsalian/debrify upstream
git -C upstream checkout a8dfae25fc1d5b45ed700baea7e0164ef99f127d
git -C upstream apply --check ../torbox-cache.patch
git -C upstream apply ../torbox-cache.patch
```
