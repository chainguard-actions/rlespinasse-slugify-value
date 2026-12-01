<!-- markdownlint-disable -->

# Hardening Report: rlespinasse--slugify-value/v1.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rlespinasse--slugify-value/v1.4.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step 'slugify' in action.yml runs slugify.sh. That script writes values taken straight from inputs to special environment files without the required `printf '%s' ... | tr -d '\n\r'` step. CS_VALUE comes from inputs.value, or from an inherited env var named by inputs.key. It is written as `echo "value=${CS_VALUE}" >> "$GITHUB_OUTPUT"` (line 62). It is also written as `echo "${PREFIX}${KEY}=${CS_VALUE}" >> "$GITHUB_ENV"` (line 78), where PREFIX and KEY come from inputs.prefix and inputs.key. A value containing a newline can add extra entries to GITHUB_ENV (for example LD_PRELOAD, NODE_OPTIONS or BASH_ENV) or to step outputs. The slug values only pass through sed, which works line by line and keeps newlines, so they are not newline-stripped either.

Locations:

- `slugify.sh:62`
- `slugify.sh:78`
- `action.yml:47`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed slugify.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/slugify.sh b/slugify.sh
index 951dbda..ed520b5 100755
--- a/slugify.sh
+++ b/slugify.sh
@@ -57,28 +57,40 @@ SLUG_CS_VALUE=$(slug "$CS_VALUE")
 SLUG_URL_VALUE=$(slug_url "$VALUE")
 SLUG_URL_CS_VALUE=$(slug_url "$CS_VALUE")
 
+sanitize() {
+  printf '%s' "$1" | tr -d '\n\r'
+}
+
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

Put the previous harden's fix back into slugify.sh. A new sanitize() helper runs printf '%s' "$1" | tr -d '\n\r' on the value, its four slugs, PREFIX and KEY before any of them is written. Every line written to GITHUB_OUTPUT, the old ::set-output fallback and GITHUB_ENV now uses the cleaned values, so a newline in an input can no longer add extra entries. Each value is passed in as a variable, not a nested command, so a failing command can't be hidden. In action.yml I also put double quotes around "$GITHUB_ACTION_PATH/slugify.sh" in the run line. That was not one of the findings; it just stops the path being split if the action's directory has a space in it. Nothing was run or tested; all changes were made by editing the files only.

