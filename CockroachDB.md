## Understand CockroachDB Transaction
- [Life of a transaction](https://github.com/cockroachdb/cockroach/wiki/Life-of-a-transaction)

## TODO
- Review Raft paper and watch Raft video. Raft replicates ops one by one. Or tow ops can proceed in parallel?
- The following two paragraphs from design doc seems to conflict with each other:

Paragraph 1:
>  If a new range replica leader is elected, it sets the low water mark for the cache to the current wall time + ε (ε = 99th percentile clock skew).

Paragraph 2:
> This is accomplished by setting the low water mark of the timestamp cache to the expiration of the previous lease plus the maximum clock offset.

- What is the difference between clock skew and clock offset?
- Learn [Van Emde Boas tree](https://en.wikipedia.org/wiki/Van_Emde_Boas_tree) in CLRS.
- Internals of MongoDB, VoltDB, CouchBase and Lucene index as illustrated in the diagram of `Read vs. Write Optimization Spectrum` section.
- `util/http.go` mentions ` ProtoEncoding includes application/x-protobuf and application/x-google-protobuf.`. But protorpc now uses `application/octet-stream` and `application/x-google-protobuf`.   

 - References: http://stackoverflow.com/a/1425984/431698
- ui project depends on OSX. Open a issue for it.
```
make: Entering directory `/home/jing/code/go/src/github.com/cockroachdb/cockroach/ui'
npm install
npm WARN engine joi-assert@0.0.3: wanted: {"node":">= 0.10.0 <= 0.11.0"} (current: {"node":"0.12.5","npm":"2.12.0"})
npm ERR! tar.unpack untar error /home/jing/.npm/array-unique/0.2.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/array-differ/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/arr-flatten/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/arr-diff/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/argparse/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/filename-regex/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/brace-expansion/1.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/combined-stream/1.0.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/delayed-stream/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/error-ex/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/concat-map/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/archy/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/graceful-readlink/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/for-in/0.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/find-up/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/fobject/0.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/balanced-match/0.2.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ctype/0.5.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/clone-stats/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/clone/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/camelcase-keys/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/diff/1.4.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/array-union/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glob-watcher/0.0.6/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/array-slice/0.2.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/fancy-log/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/for-own/0.1.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ansi-wrap/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/forever-agent/0.6.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/has-gulplog/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/binary-extensions/1.3.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/assert-plus/0.1.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/async/0.2.10/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/caseless/0.11.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/hawk/3.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/braces/1.8.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/aws-sign2/0.6.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/bl/0.9.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/builtin-modules/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/assertion-error/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/async-each/0.1.6/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/beeper/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/anymatch/1.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/findup-sync/0.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/content-type/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/fill-range/2.2.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/deep-extend/0.2.11/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/bytes/2.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/find-index/0.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/arrify/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/body-parser/1.14.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/camelcase/1.2.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/convert-source-map/1.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/configstore/0.3.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/definition-header/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/faye-websocket/0.7.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/duplexer2/0.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/expand-range/1.8.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/cliui/2.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/hosted-git-info/2.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/del/2.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/boom/2.10.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/decamelize/1.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/end-of-stream/0.1.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/extend/2.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/core-util-is/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/duplexer/0.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/indent-string/2.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/chokidar/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/commander/2.9.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/expand-brackets/0.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/extglob/0.3.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/colors/1.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/depd/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/escape-string-regexp/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/asn1/0.1.11/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glogg/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/deprecated/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/generate-object-property/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/extsprintf/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/duplexify/3.4.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/generate-function/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glob-stream/3.1.18/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/form-data/1.0.0-rc3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/inflight/1.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/first-chunk-stream/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/http-errors/1.3.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/center-align/0.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/isobject/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/css-parse/1.7.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/defaults/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-extglob/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-path-cwd/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/array-uniq/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/event-stream/3.3.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/got/3.3.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp-sourcemaps/1.6.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp-rename/1.2.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glob-parent/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/globule/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/graceful-fs/4.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/jsonpointer/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-path-in-cwd/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gaze/0.5.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glob-base/0.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/deep-freeze/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/cryptiles/2.0.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/flagged-respawn/0.3.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/foreach/2.0.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/has-ansi/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp-util/3.0.7/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glob/5.0.15/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/exit/0.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/debug/2.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/joi-assert/0.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulplog/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/from/0.1.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp-livereload/3.8.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/get-stdin/5.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._baseflatten/3.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._isiterateecall/3.0.9/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ee-first/1.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp-stylus/2.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/isstream/0.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/globby/3.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/http-signature/0.11.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/indx/0.2.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-builtin-module/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-buffer/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lcid/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/inherits/2.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/infinity-agent/2.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/hoek/2.16.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._reescape/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ini/1.3.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._basetostring/3.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-finite/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/json-pointer/0.2.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/invert-kv/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._basecopy/3.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-npm/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._getnative/3.9.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lazy.js/0.3.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-equal-shallow/0.1.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/merge-stream/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-glob/2.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp-typescript/2.9.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lru-cache/2.7.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-binary-path/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ms/0.7.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.keys/3.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-number/1.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/map-stream/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.restparam/3.6.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/longest/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lazy-cache/0.2.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/isarray/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-valid-glob/0.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/json-stringify-safe/5.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/kind-of/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-my-json-valid/2.12.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-path-inside/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-primitive/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-utf8/0.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/iconv-lite/0.4.12/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-redirect/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-property/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-dotfile/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/mime-db/1.19.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/load-json-file/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/on-finished/2.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/osenv/0.1.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/parse-glob/3.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/liftoff/2.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/joi/4.9.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/livereload-js/2.2.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/os-homedir/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/isemail/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/parse-json/2.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/pinkie-promise/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._bindcallback/3.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/pify/2.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.escape/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.isarguments/3.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.flatten/3.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._reinterpolate/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._reevaluate/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._basevalues/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/object-assign/4.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/interpret/0.6.6/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/process-nextick-args/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.defaults/3.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/loud-rejection/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.templatesettings/3.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.isarray/3.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._createassigner/3.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lowercase-keys/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/mout/0.5.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/path-exists/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/package-json/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/map-obj/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/path-type/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash._baseassign/3.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.assign/3.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/prepend-http/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/mime-types/2.1.7/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/regex-cache/0.4.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/open/0.0.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/micromatch/2.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/miniwrite/0.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/preserve/0.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/media-typer/0.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/minichain/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/mini-lr/0.1.8/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ministyle/0.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/multipipe/0.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/nested-error-stacks/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/oauth-sign/0.8.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/normalize-package-data/2.3.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/minimist/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/spdx-exceptions/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/nan/2.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/minimatch/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/object.omit/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/sprintf-js/1.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/minitable/0.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/lodash.template/3.6.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/is-stream/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/meow/3.5.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/parseurl/1.3.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/optimist/0.6.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/strip-bom/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/supports-color/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/success-symbol/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/string_decoder/0.10.31/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/os-locale/1.4.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/once/1.3.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/repeat-string/1.5.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/replace-ext/0.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/sigmund/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/randomatic/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/path-is-absolute/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/qs/2.2.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/pinkie/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/orchestrator/0.3.7/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/glob2base/0.0.12/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/tunnel-agent/0.4.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/read-pkg-up/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/number-is-nan/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/sequencify/0.0.7/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/pause-stream/0.0.11/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/pretty-hrtime/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/read-pkg/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/readable-stream/1.1.13/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/stringstream/0.0.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/parsimmon/0.5.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/redent/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/raw-body/2.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/rechoir/0.6.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/read-all-stream/3.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/pjs/5.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/sax/0.5.8/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ordered-read-streams/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/repeat-element/1.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/repeating/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/semver-diff/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/path-is-inside/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/right-align/0.1.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/spdx-correct/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/split/0.3.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/sparkles/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/statuses/1.2.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/registry-url/3.0.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/source-map/0.5.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/spdx-license-ids/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/v8flags/2.0.10/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/readdirp/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/request/2.65.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/spdx-expression-parse/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/string-length/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/stream-consume/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/stampit/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/stream-combiner/0.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/topo/1.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/strip-ansi/3.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/resolve/1.1.6/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/unpipe/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/vinyl/0.5.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/through2-filter/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/trim-newlines/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/tough-cookie/2.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/strip-bom-stream/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/type-is/1.6.9/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/type-detect/0.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/through2/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/sntp/1.0.9/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/through/2.3.8/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ansi-green/0.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/os-tmpdir/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/when/3.7.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/uuid/2.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/underscore/1.8.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/vinyl-sourcemaps-apply/0.1.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/window-size/0.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/util-deprecate/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/uglify-to-browserify/1.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/xdg-basedir/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/unique-stream/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/wrappy/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/timed-out/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/validate-npm-package-license/3.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/uri-templates/0.1.9/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/websocket-driver/0.6.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/websocket-extensions/0.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/wordwrap/0.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/tildify/1.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/underscore.string/3.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/universal-analytics/0.3.9/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/xtend/4.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ansi-regex/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/accord/0.20.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/align-text/0.1.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/yargs/3.5.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/ansi-styles/2.1.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/amdefine/1.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/update-notifier/0.2.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/y18n/3.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/vinyl-fs/0.3.14/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/moment/2.10.6/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/xregexp/2.0.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/verror/1.4.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/chalk/1.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/bluebird/1.2.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/detect-indent/0.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/dateformat/1.0.11/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/gulp/3.9.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/bower/1.6.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/har-validator/2.0.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/js-yaml/3.4.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/jsesc/0.5.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/latest-version/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/rimraf/2.4.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/mkdirp/0.5.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/shonkwrap/1.2.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/esprima/2.7.0/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/semver/4.3.6/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/user-home/1.1.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/strip-json-comments/1.0.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/strip-indent/1.0.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/typescript/1.6.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/tsd/0.6.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/stylint/1.2.5/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/stylus/0.52.4/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/tslint/3.0.0-dev.1/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/rc/1.1.2/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/npm/3.3.11/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/node-uuid/1.4.3/package.tgz
npm ERR! tar.unpack untar error /home/jing/.npm/uglify-js/2.5.0/package.tgz
npm ERR! Linux 3.13.0-66-generic
npm ERR! argv "node" "/usr/local/bin/npm" "install"
npm ERR! node v0.12.5
npm ERR! npm  v2.12.0
npm ERR! code EBADPLATFORM

npm ERR! notsup Unsupported
npm ERR! notsup Not compatible with your operating system or architecture: fsevents@1.0.2
npm ERR! notsup Valid OS:    darwin
npm ERR! notsup Valid Arch:  any
npm ERR! notsup Actual OS:   linux
npm ERR! notsup Actual Arch: x64

npm ERR! Please include the following file with any support request:
npm ERR!     /home/jing/code/go/src/github.com/cockroachdb/cockroach/ui/npm-debug.log
make: *** [npm.installed] Error 1
make: Leaving directory `/home/jing/code/go/src/github.com/cockroachdb/cockroach/ui'

```
 
## Code

```
DIR=$(mktemp -d /tmp/dbXXXXXX)
./cockroach cert create-ca
./cockroach cert create-node 172.17.0.10 localhost $(hostname)
./cockroach cert create-client root
./cockroach init --stores=ssd=$DIR
./cockroach start --stores=ssd="$DIR" >ck.log 2>&1 --gossip=self= &

./cockroach sql --addr 172.17.0.10:26257
```

```
git push fork --delete
```

- `/tmp/.agnc` permission problem

## Spanner VS CockroachDB
- Spanner has fragments, directory, tablet and spanserver. CockroachDB has range and nodes.
- Spanner uses one Paxos group for one tablet. CockroachDB use one Raft group for one node (MultiRaft).
- Spanner many have multiple hierarchies. CockroachDB use one monolithic map for all tables.