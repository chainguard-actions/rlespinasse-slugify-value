<!-- markdownlint-disable -->

# Hardening Report: rlespinasse--slugify-value/v1.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rlespinasse--slugify-value/v1.4.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step `slugify` (action.yml line 47) runs slugify.sh. That script writes values that come from workflow input to $GITHUB_OUTPUT and $GITHUB_ENV, and nothing strips the newlines from them first. `CS_VALUE` comes from `inputs.value` (INPUT_VALUE), or from an inherited env var whose name is given in INPUT_KEY via `${!INPUT_KEY}`. It is written as-is: `echo "value=${CS_VALUE}" >> "$GITHUB_OUTPUT"` (line 62) and `echo "${PREFIX}${KEY}=${CS_VALUE}" >> "$GITHUB_ENV"` (line 78). KEY and PREFIX, which come from `inputs.key` and `inputs.prefix`, are also used unsanitized as the names of the GITHUB_ENV variables (lines 78-82). The slug values don't fix this either: sed works one line at a time, so newlines survive. A value containing a newline can therefore add any extra environment variable (for example LD_PRELOAD or NODE_OPTIONS) or any extra output. The fix is to sanitize each value with `printf '%s' "$X" | tr -d '\n\r'` before writing it.

Locations:

- `action.yml:47`
- `slugify.sh:62`
- `slugify.sh:78`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed slugify.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/slugify.sh b/slugify.sh
index 951dbda..d1c8984 100755
--- a/slugify.sh
+++ b/slugify.sh
@@ -52,33 +52,46 @@ reduce() {
   sed -E 's/-*$//' <<<"$reduced_value"
 }
 
+sanitize() {
+  printf '%s' "$1" | tr -d '\n\r'
+}
+
 SLUG_VALUE=$(slug "$VALUE")
 SLUG_CS_VALUE=$(slug "$CS_VALUE")
 SLUG_URL_VALUE=$(slug_url "$VALUE")
 SLUG_URL_CS_VALUE=$(slug_url "$CS_VALUE")
 
+# Sanitize all values before writing to GITHUB_OUTPUT / GITHUB_ENV
+SAFE_CS_VALUE=$(sanitize "$CS_VALUE")
+SAFE_SLUG_VALUE=$(sanitize "$SLUG_VALUE")
+SAFE_SLUG_CS_VALUE=$(sanitize "$SLUG_CS_VALUE")
+SAFE_SLUG_URL_VALUE=$(sanitize "$SLUG_URL_VALUE")
+SAFE_SLUG_URL_CS_VALUE=$(sanitize "$SLUG_URL_CS_VALUE")
+SAFE_PREFIX=$(sanitize "$PREFIX")
+SAFE_KEY=$(sanitize "$KEY")
+
 if [ -f "$GITHUB_OUTPUT" ]; then
   {
-    echo "value=${CS_VALUE}" 
-    echo "slug=${SLUG_VALUE}"
-    echo "slug-cs=${SLUG_CS_VALUE}"
-    echo "slug-url=${SLUG_URL_VALUE}"
-    echo "slug-url-cs=${SLUG_URL_CS_VALUE}"
+    echo "value=${SAFE_CS_VALUE}"
+    echo "slug=${SAFE_SLUG_VALUE}"
+    echo "slug-cs=${SAFE_SLUG_CS_VALUE}"
+    echo "slug-url=${SAFE_SLUG_URL_VALUE}"
+    echo "slug-url-cs=${SAFE_SLUG_URL_CS_VALUE}"
   } >> "$GITHUB_OUTPUT"
 else
-  echo "::set-output name=value::${CS_VALUE}" 
-  echo "::set-output name=slug::${SLUG_VALUE}"
-  echo "::set-output name=slug-cs::${SLUG_CS_VALUE}"
-  echo "::set-output name=slug-url::${SLUG_URL_VALUE}"
-  echo "::set-output name=slug-url-cs::${SLUG_URL_CS_VALUE}"
+  echo "::set-output name=value::${SAFE_CS_VALUE}"
+  echo "::set-output name=slug::${SAFE_SLUG_VALUE}"
+  echo "::set-output name=slug-cs::${SAFE_SLUG_CS_VALUE}"
+  echo "::set-output name=slug-url::${SAFE_SLUG_URL_VALUE}"
+  echo "::set-output name=slug-url-cs::${SAFE_SLUG_URL_CS_VALUE}"
 fi
 
 if [ "${INPUT_PUBLISH_ENV}" == "true" ]; then
   {
-    echo "${PREFIX}${KEY}=${CS_VALUE}"
-    echo "${PREFIX}${KEY}_SLUG=${SLUG_VALUE}"
-    echo "${PREFIX}${KEY}_SLUG_CS=${SLUG_CS_VALUE}"
-    echo "${PREFIX}${KEY}_SLUG_URL=${SLUG_URL_VALUE}"
-    echo "${PREFIX}${KEY}_SLUG_URL_CS=${SLUG_URL_CS_VALUE}"
+    echo "${SAFE_PREFIX}${SAFE_KEY}=${SAFE_CS_VALUE}"
+    echo "${SAFE_PREFIX}${SAFE_KEY}_SLUG=${SAFE_SLUG_VALUE}"
+    echo "${SAFE_PREFIX}${SAFE_KEY}_SLUG_CS=${SAFE_SLUG_CS_VALUE}"
+    echo "${SAFE_PREFIX}${SAFE_KEY}_SLUG_URL=${SAFE_SLUG_URL_VALUE}"
+    echo "${SAFE_PREFIX}${SAFE_KEY}_SLUG_URL_CS=${SAFE_SLUG_URL_CS_VALUE}"
   } >>"$GITHUB_ENV"
 fi

```

Locations:

- `slugify.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

Put the previous harden's fix back in slugify.sh. A new sanitize() helper runs printf '%s' | tr -d '\n\r' on each value. It strips newlines from CS_VALUE, all four slug values, PREFIX and KEY before anything is written to GITHUB_OUTPUT, to GITHUB_ENV or to the legacy ::set-output commands. Each sanitize call takes a plain variable rather than a nested command, so no command's exit status is hidden. In action.yml I also put the script path in double quotes. Nothing was run to test these changes.

