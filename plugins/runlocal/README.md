# RunLocal

RunLocal ports and optimizes your Physical AI stack for your target edge
hardware. The plugin helps your coding agent sign in, discover the RunLocal
tools, and follow the RunLocal guide to prepare and review a Request Package
locally. Through RunLocal, you can validate and submit the package, track the
request, and retrieve optimized code and artifacts for local integration and
validation.

## What data goes to RunLocal

The skill directs your agent to keep trained weights and other private values
in your environment and ask before uploading. Remote validation also sends
request data to RunLocal. Review the package before sending it. Graphs, metadata,
and sample inputs can contain sensitive information.

The package contains a skill and its listing assets. The agent can use an
existing API key or the browser device sign-in. After sign-in it follows the
RunLocal guide using the HTTP API or the optional `rlx` CLI.

Ask your coding agent to prepare a package for local review.

> Help me prepare and review a RunLocal Request Package for this workload. Ask before sending project data.

See the [RunLocal agent guide](https://www.runlocal.ai/docs/agents).
