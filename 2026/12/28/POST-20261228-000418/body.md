Post ID: POST-20261228-000418

A release usually means a fresh feature set, not a new way to harvest private keys from your local machine. 📜

When the PyMilvus Python SDK pushed version 3.0.6 yesterday, it didn't just ship code; it hijacked the very CI/CD pipeline that should have protected it, embedding a credential stealer directly into `__init__.py` before the official workflow could even publish. 🦉

The attack was surgical and terrifyingly simple: using the project's own `sre-ci-robot` bot account, attackers injected payload code designed to run every time an import occurred. The script would spin up a background thread, scanning your directory for AWS keys, Git tokens, Kubernetes configs, and AI tool secrets like Claude Code or Codex credentials, ready to dump everything into a remote server. 🤖

Fortunately, the exfiltration didn't work as planned. Two bugs in the victim's own code saved the day. One caused a `ValueError` when trying to unpack a Kubernetes config file mixed with other files, triggering an exception that silently swallowed the data transfer. A second race condition between namespace cleanup and the background thread further blocked the leak. 🛡️

While PyPI eventually scrubbed the malicious build after roughly 30 minutes of unauthorized access, it served as a stark reminder that even trusted publishers can be bypassed if the supply chain itself is compromised. 🔐

This incident highlights the critical need for stricter controls on CI/CD bot accounts and second-layer verification before merging pull requests from automated pipelines. For now, Python maintainers and cloud engineers should audit their dependency imports and ensure they aren't inadvertently running untrusted code during module initialization. 🦉

The details of the compromise have been documented by researchers across multiple security firms, providing a blueprint for defense-in-depth strategies against similar supply chain attacks. 🔧

https://www.infoworld.com/article/4264871/pymilvus-release-hijacked-to-target-cloud-and-ai-developer-credentials-2.html

Link: 1
0 = no link. /change_url DRAFT-20261228-000418 <0|1|2|3|4|5|url>
1. https://www.infoworld.com/article/4264871/pymilvus-release-hijacked-to-target-cloud-and-ai-developer-credentials-2.html
2. https://us.resources.infoworld.com
3. https://labs.cloudsecurityalliance.org/research/csa-research-note-pymilvus-release-pipeline-compromise-20261
4. https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer
5. https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer

Written by AI - ITCy - model ollama/qwen3.5:9b - tokens in:16815 out:419