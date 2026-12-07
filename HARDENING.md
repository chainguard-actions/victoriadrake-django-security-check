<!-- markdownlint-disable -->

# Hardening Report: victoriadrake--django-security-check/v1.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **victoriadrake--django-security-check/v1.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Rule (b) violation: entrypoint.sh uses multiple unquoted shell variable expansions of workflow-controlled (untrusted) environment variables. The variables MANAGE_PATH and REQS are constructed from caller-supplied env vars APP_PATH and DEP_PATH (set by the calling workflow), and FAIL is derived from FAIL_LEVEL. These are used unquoted in shell commands such as `cd $REQS`, `cd $MANAGE_PATH`, `pip install -r $REQS`, and `--fail-level ${FAIL}`. An attacker controlling these env vars could inject shell metacharacters (e.g. spaces, semicolons, pipes) to execute arbitrary commands. All expansions of workflow-controllable variables must be double-quoted (e.g. `cd "$REQS"`, `cd "$MANAGE_PATH"`, `pip install -r "$REQS"`, `--fail-level "${FAIL}"`).

Offending lines:
- Line 9:  `echo -e "Path to manage.py set as: " $MANAGE_PATH`
- Line 10: `echo -e "Requirements path set as: " $REQS`
- Line 13: `cd $REQS`
- Line 14: `cd $MANAGE_PATH && ... --fail-level ${FAIL}`
- Line 17: `pip install -r $REQS`
- Line 18: `cd $MANAGE_PATH && ... --fail-level ${FAIL}`
- Line 22: `cd $MANAGE_PATH && ... --fail-level ${FAIL}`

Locations:

- `entrypoint.sh:9`
- `entrypoint.sh:10`
- `entrypoint.sh:13`
- `entrypoint.sh:14`
- `entrypoint.sh:17`
- `entrypoint.sh:18`
- `entrypoint.sh:22`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 7a293f1..c3b3099 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -6,23 +6,23 @@ FAIL=${FAIL_LEVEL:=ERROR}
 MANAGE_PATH=${GITHUB_WORKSPACE}/${APP_PATH}
 REQS=${GITHUB_WORKSPACE}/${DEP_PATH}
 
-echo -e "Path to manage.py set as: " $MANAGE_PATH
-echo -e "Requirements path set as: " $REQS
+echo -e "Path to manage.py set as: " "$MANAGE_PATH"
+echo -e "Requirements path set as: " "$REQS"
 
 if [[ "$ENV_TYPE" == "pipenv" ]]; then
-    cd $REQS
+    cd "$REQS"
     pip3 install pipenv
     PIPENV_IGNORE_VIRTUALENVS=1 pipenv install
-    cd $MANAGE_PATH && PIPENV_IGNORE_VIRTUALENVS=1 pipenv run python3 manage.py check --deploy --fail-level ${FAIL} &> output.txt
+    cd "$MANAGE_PATH" && PIPENV_IGNORE_VIRTUALENVS=1 pipenv run python3 manage.py check --deploy --fail-level "${FAIL}" &> output.txt
 fi
 if [[ "$ENV_TYPE" == "venv" ]]; then
-    pip install -r $REQS
-    cd $MANAGE_PATH && python manage.py check --deploy --fail-level ${FAIL} &> output.txt
+    pip install -r "$REQS"
+    cd "$MANAGE_PATH" && python manage.py check --deploy --fail-level "${FAIL}" &> output.txt
 fi
 if [[ -z "$ENV_TYPE" ]]; then
     echo "No virtual environment specified."
     pip install django
-    cd $MANAGE_PATH && python manage.py check --deploy --fail-level ${FAIL} &> output.txt
+    cd "$MANAGE_PATH" && python manage.py check --deploy --fail-level "${FAIL}" &> output.txt
 fi
 
 echo -e "\n--------- Django Security Check results ---------"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

I re-applied the previous harden's patch to entrypoint.sh. Every expansion of $MANAGE_PATH, $REQS and ${FAIL} in the echo, cd, pip install -r and --fail-level lines is now in double quotes. Nothing else changed: the bash shebang, the decision to leave out 'set -e', and the script's logic are all as upstream had them. I haven't run the action to test it.

