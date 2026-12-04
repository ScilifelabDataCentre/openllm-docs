# Connect to OpenCode

[OpenCode](https://opencode.ai/docs/) is an open-source, AI-powered coding assistant. This guide explains how to configure OpenCode to use the self-hosted SciLifeLab OpenLLM API.

## Prerequisites

In order to connect SciLifeLab OpenLLM to OpenCode on your computer, you need to have [obtained an API key from your user account](../getting-started-api/). You also need OpenCode to be installed on your computer. You can follow the [official OpenCode guide to install it](https://opencode.ai/docs/).

## Configuring OpenCode

Once you have your API key, you can configure OpenCode to use the SciLifeLab OpenLLM API. The configuration is stored in an `opencode.jsonc` file in the OpenCode configuration directory.

### OpenCode versions

OpenCode currently has two major versions, 1.x and 2.x, and they use different configuration formats. Check which version you have:

```bash
opencode --version
```

- **OpenCode 1.x** uses the `provider` format, with `npm` and `options`.
- **OpenCode 2.x** uses the `providers` format, with `package` and `settings`. It can also read the 1.x format, so the 1.x configuration below works on both versions.

OpenCode 1.x cannot read the 2.x format: if you use the 2.x configuration with OpenCode 1.x, SciLifeLab OpenLLM will not show up. Regular updates keep OpenCode 1.x on the 1.x line. To upgrade to 2.x see the [official migration guide](https://opencode.ai/docs/migrate-v1/) and also to know the changes between the versions.

### Configuration file

1. Open your OpenCode configuration file located at `~/.config/opencode/opencode.jsonc`
2. Add or modify the configuration to include the SciLifeLab OpenLLM API settings, using the format for your OpenCode version:

**OpenCode 1.x** (also works with 2.x)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "scilifelab": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "SciLifeLab OpenLLM",
      "options": {
        "baseURL": "https://openllm.scilifelab.se/api",
        "apiKey": "sk-your-api-key-here"
      },
      "models": {
        "Qwen3-235B-A22B": {
          "name": "Qwen3-235B-A22B",
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    }
  },
  "model": "scilifelab/Qwen3-235B-A22B"
}
```

**OpenCode 2.x**

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "scilifelab": {
      "package": "@opencode/ai/providers/openai-compatible",
      "name": "SciLifeLab OpenLLM",
      "settings": {
        "baseURL": "https://openllm.scilifelab.se/api",
        "apiKey": "sk-your-api-key-here"
      },
      "models": {
        "Qwen3-235B-A22B": {
          "name": "Qwen3-235B-A22B",
          "capabilities": {
            "tools": true,
            "input": ["text"],
            "output": ["text"]
          },
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    }
  },
  "model": "scilifelab/Qwen3-235B-A22B"
}
```

Replace `sk-your-api-key-here` with your actual API key from the SciLifeLab OpenLLM service, or keep the key out of the file as described in the next section. You can also replace the model references in this configuration with a model of your choice from the [current list of models that we offer](../docs/models/).

The `model` field sets the default model, written as the provider ID followed by the model ID (`scilifelab/Qwen3-235B-A22B`). The `limit` block tells OpenCode how large the model's context window is, so it can compact long conversations before they exceed it.

### Keeping your API key out of the configuration file

Instead of writing your API key directly in the configuration file, you can let OpenCode read it from an environment variable or from a separate file. In both cases, you replace the `apiKey` line inside `options` (OpenCode 1.x) or `settings` (OpenCode 2.x).

#### Using an environment variable

```json
"apiKey": "{env:OPENLLM_API_KEY}"
```

On OpenCode 1.x, export the variable in your shell profile (for example `~/.zshrc` or `~/.bashrc`), then open a new terminal before starting OpenCode:

```bash
export OPENLLM_API_KEY="sk-your-api-key-here"
```

On OpenCode 2.x, OpenCode runs as a background service that keeps the environment it was started with, so a shell export only reaches it if the service is started from that shell. Save the variable in the service configuration instead:

```bash
opencode service set env OPENLLM_API_KEY "sk-your-api-key-here"
opencode service start
```

If the variable is not set, OpenCode uses an empty API key and requests fail with a 401 error.

#### Using a file

You can also add your API key by pointing it to a file:

```json
"apiKey": "{file:~/.secrets/scilifelab-openllm-key}"
```

Create the file once and make it readable only by you:

```bash
mkdir -p -m 700 ~/.secrets
printf '%s' "sk-your-api-key-here" > ~/.secrets/scilifelab-openllm-key
chmod 600 ~/.secrets/scilifelab-openllm-key
```

This works the same way on OpenCode 1.x and 2.x, and makes it easier to share your configuration without leaking secrets.

### Adding a new model

To add a different model to your configuration, you need to add a new entry to the `models` object of the `scilifelab` provider. Here's an example of how to add the `gemma3-27b` model, with image input enabled:

**OpenCode 1.x**

```json
"Qwen/Qwen3.8-27B": {
  "name": "Qwen/Qwen3.8-27B",
  "attachment": true,
  "modalities": {
    "input": ["text", "image"],
    "output": ["text"]
  }
}
```

**OpenCode 2.x**

```json
"Qwen/Qwen3.8-27B": {
  "name": "Qwen/Qwen3.8-27B",
  "capabilities": {
    "tools": true,
    "input": ["text", "image"],
    "output": ["text"]
  }
}
```

1. Copy the example entry above for your OpenCode version
2. Add it to the `models` object of the `scilifelab` provider in your `opencode.jsonc` file, with a comma after the previous model entry
3. Update the `model` field to "scilifelab/Qwen/Qwen3.8-27B" to use this model as default
4. Save the file and restart OpenCode

You can use this pattern to add any other available model by changing the model ID (the key of the entry) and the `name` field to match the model you want to use. If you know the model's context window, add a `limit` block as in the configuration above.

## Selecting the right model


To switch to a different model in OpenCode, you can modify the `opencode.json` configuration file. Follow these steps:

1. Add a new model entry to the `models` object using the example in the "Adding a new model" section
2. Update the `model` field to match the model you want to use, for example "scilifelab/gemma3-27b"
3. Save the file and restart OpenCode

You can also switch between the models in your configuration at any time with the `/models` command inside OpenCode.


## Testing your configuration

To verify that OpenCode is properly configured, start OpenCode in a project folder and try a simple request:

```python
# Ask OpenCode to explain this function
def calculate_pcr_efficiency(cq_values, template_concentrations):
    """Calculate PCR amplification efficiency from standard curve."""
    import numpy as np
    slope, intercept = np.polyfit(np.log10(template_concentrations), cq_values, 1)
    efficiency = 10**(-1/slope) - 1
    return efficiency * 100  # Return as percentage
```

If OpenCode responds with an explanation of the function, your configuration is working correctly.

## Usage tips

- **Be specific in your requests**: Clear, detailed prompts yield better results
- **Use system prompts**: You can set the context for your requests to guide the model's behavior, for example with an `AGENTS.md` file in your project
- **Consider token limits**: Large files or complex requests may exceed token limits; break them into smaller chunks when needed
- **Temperature settings**: For deterministic code generation or explanation, consider setting temperature to 0

## Troubleshooting

- **SciLifeLab OpenLLM does not show up in `/models`**: Check that your configuration uses the format for your OpenCode version (`opencode --version`), since OpenCode 1.x cannot read the 2.x format. Also check that the file is at `~/.config/opencode/opencode.json` or in the project folder you start OpenCode from, then restart OpenCode (on OpenCode 2.x, run `opencode service restart`).
- **SciLifeLab OpenLLM is not listed in `/connect`**: This is expected. The provider is defined in your configuration file, so you do not need `/connect`. Use `/models` to select a model.
- **"Unauthorized" or 401 error**: Your API key is invalid or expired. Regenerate it in Open WebUI (**Settings → Account → API Keys**). If you use `{env:...}` or `{file:...}`, check that the variable is set for OpenCode or that the file exists at that path.
- **"Not Found" or 404 error**: Check that `baseURL` is `https://openllm.scilifelab.se/api`, without `/v1` at the end.
- **"Model not found" error**: The model ID in your configuration doesn't match what's available. Check `/api/models` for the exact name.

For additional support, refer to the [Troubleshooting section](../getting-started-api/#troubleshooting) in the Getting Started guide, get in touch with others in the SciLifeLab Slack channel (#openllm_pilot_users) or contact the team behind the service by email ([openllm@scilifelab.se](mailto:openllm@scilifelab.se)).
