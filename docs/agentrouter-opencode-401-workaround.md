# AgentRouter + OpenCode: 401 Invalid API Key Workaround

This guide documents a configuration that successfully worked in one
tested environment:

-   **OS:** Ubuntu 24.04 running under WSL2
-   **OpenCode:** `1.19.6`
-   **Provider package:** `@ai-sdk/openai`
-   **AgentRouter API base URL:** `https://agentrouter.org/v1`
-   **Tested model:** `agentrouter/gpt-6.2-astra`
-   **Smoke test:** `2+2` returned `4`

> **Important:** This is a community-reported workaround, not an
> official or universal fix. It worked in the environment listed above.
> Your AgentRouter account, API key permissions, available models, and
> OpenCode version may differ.

## 1. Symptoms

This workaround may be worth trying if OpenCode reports an
authentication error such as:

``` text
401 Invalid API Key
```

In the reported setup, a configuration using the following combination
returned HTTP 401:

-   `@ai-sdk/openai-compatible`
-   `https://co.agentrouter.org/v1`
-   API key supplied through the `AGENTROUTER_API_KEY` environment
    variable

Changing to the provider package and endpoint documented in the working
setup below resolved the user's OpenCode test.

A 401 response can have other causes too, including an invalid, revoked,
expired, or incorrectly provisioned API key. This guide does not
establish that every 401 has the same cause.

## 2. Install OpenCode

First, try the normal installation:

``` bash
npm install -g opencode-ai@latest
```

Check the installed version:

``` bash
opencode --version
```

### If the package postinstall script does not run

On the reported Ubuntu/WSL2 setup, the following alternative worked:

``` bash
npm uninstall -g opencode-ai
npm install -g opencode-ai@latest --allow-scripts=opencode-ai

cd "$(npm root -g)/opencode-ai"
node postinstall.mjs

opencode --version
```

The manual `node postinstall.mjs` step was used after installation in
the tested environment. Do not run uninstall/reinstall commands if
OpenCode is already installed and working; this step is only for an
installation/postinstall problem.

## 3. Create the OpenCode configuration

The working configuration was stored at:

``` text
~/.opencode/opencode.json
```

Create the directory and open the file:

``` bash
mkdir -p ~/.opencode
nano ~/.opencode/opencode.json
```

Add the following JSON:

``` json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "agentrouter": {
      "npm": "@ai-sdk/openai",
      "name": "AgentRouter",
      "options": {
        "baseURL": "https://agentrouter.org/v1",
        "apiKey": "YOUR_AGENTROUTER_API_KEY"
      },
      "models": {
        "gpt-6.2-sol": {
          "name": "GPT-6.2 Sol",
          "limit": {
            "context": 131072,
            "output": 32768
          }
        },
        "gpt-6.2-astra": {
          "name": "GPT-6.2 Astra",
          "limit": {
            "context": 131072,
            "output": 32768
          }
        }
      }
    }
  }
}
```

Replace `YOUR_AGENTROUTER_API_KEY` with your own key. Keep the key
private.

### API key security

-   Never commit a real API key to Git.
-   Never paste a real key into GitHub issues, pull requests,
    screenshots, or public logs.
-   If a key has been exposed, revoke it in the provider dashboard and
    create a replacement.
-   Make sure `~/.opencode/opencode.json` is not accidentally included
    in a repository commit.
-   Consider restricting its permissions:

``` bash
chmod 700 ~/.opencode
chmod 600 ~/.opencode/opencode.json
```

## 4. Launch OpenCode and select a model

Start OpenCode:

``` bash
opencode
```

Inside the OpenCode interface:

1.  Run `/models`.
2.  Find the `agentrouter` provider.
3.  Select `agentrouter/gpt-6.2-sol` or `agentrouter/gpt-6.2-astra`.
4.  Send a simple prompt:

``` text
2+2
```

### Successful test reported

The user's test returned:

``` text
2+2
4

Build · GPT-6.2 Astra · 6.0s
```

This confirms that the selected model responded in that particular
environment. It does not guarantee that every model listed in the
example is enabled for every AgentRouter account.

## 5. Important configuration difference

The key difference in the working test was:

  ----------------------------------------------------------------------------------------
  Setting                 Previous failing setup            Working setup
  ----------------------- --------------------------------- ------------------------------
  SDK package             `@ai-sdk/openai-compatible`       `@ai-sdk/openai`

  Base URL                `https://co.agentrouter.org/v1`   `https://agentrouter.org/v1`

  Key configuration       `AGENTROUTER_API_KEY` environment `options.apiKey` in
                          variable                          `~/.opencode/opencode.json`

  Result in this user's   HTTP 401                          Model answered `2+2` with `4`
  test                                                      
  ----------------------------------------------------------------------------------------

This comparison records one user's observed result. It is not proof that
the previous endpoint or SDK package is broken for everyone.

## 6. Troubleshooting checklist

If the setup still fails:

1.  Confirm the OpenCode version:

    ``` bash
    opencode --version
    ```

2.  Confirm the configuration file exists:

    ``` bash
    ls -l ~/.opencode/opencode.json
    ```

3.  Validate the JSON syntax:

    ``` bash
    python3 -m json.tool ~/.opencode/opencode.json >/dev/null \
      && echo "JSON is valid"
    ```

4.  Check that the API key is current, active, and copied correctly. Do
    not print it in terminal output or share it publicly.

5.  Confirm that the model ID is available to your AgentRouter API
    key/account.

6.  Reopen OpenCode, run `/models`, and select the provider model again.

7.  If the API still returns 401, check the AgentRouter dashboard and
    official documentation for key status, access permissions, and
    endpoint changes. A local OpenCode reinstall cannot repair a key
    rejected by the API service.

When asking for help, share the OpenCode version, operating system,
sanitized configuration (replace the API key with `REDACTED`), selected
model ID, and exact error response. Never share the real key.

## 7. References

-   AgentRouter documentation: <https://agentrouter.org/>
-   OpenCode documentation: <https://opencode.ai/docs/>
-   Related AgentRouter report:
    <https://github.com/agentrouter-org/docs/issues/64>

## 8. Tested result and limitations

The setup in this document was tested by one user on Ubuntu 24.04/WSL2
with OpenCode `1.19.6`. The user selected `agentrouter/gpt-6.2-astra`
and received `4` for the prompt `2+2`.

The guide is intended to share that reproducible configuration and help
others investigate similar errors. It is not an official AgentRouter
support statement, and it should be re-tested when OpenCode, AgentRouter
endpoints, SDK packages, or model availability change.
