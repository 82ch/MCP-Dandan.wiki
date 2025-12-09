<html>
<body>
<!--StartFragment-->
<p>MCP-Dandan offers various configuration options, allowing users to customize the level of MCP communication monitoring and detection.</p>
<p>The following items cover only the settings that users can configure directly via the <strong>UI</strong> .</p>

<img width="700" height="400" alt="스크린샷 2025-12-09 145319" src="https://github.com/user-attachments/assets/aab2f45e-48bb-40e7-887c-d73dcf73db7a" />


<h2>1. Engine Settings</h2>
<p>MCP-Dandan provides a total of <strong>5 detection engines</strong>. Each engine can be individually enabled (<strong>ON</strong>) or disabled (<strong>OFF</strong>) from the Settings screen.</p>

Engine Name | Detection Scope
-- | --
command_injection_engine | Detects arbitrary command execution attempts.
data_exfiltration_engine | Detects attempts to transmit data externally and data leakage activities.
file_system_exposure_engine | Detects sensitive file access and path traversal attempts.
pii_leak_engine | Detects leakage of PII (Personally Identifiable Information) and sensitive data.
tool_poisoning_engine | Detects malicious manipulation and poisoning based on Tool descriptions.


<p>Each engine can be toggled On/Off as needed.</p>
<p><strong>You must restart MCP-Dandan after changing engine settings for the changes to take effect.</strong></p>

<h2>2. LLM API Key Settings</h2>
<p>Some detection engines (e.g., Tool Poisoning Engine) utilize external LLMs for precise analysis. MCP-Dandan supports the registration of a <strong>Mistral API Key</strong>.</p>
<ul>
<li>You can enter your API Key on the <strong>Settings</strong> screen.</li>
<li>The entered API Key is <strong>stored locally on your disk</strong> and is never transmitted externally.</li>
<li><strong>Validity checks</strong> are performed immediately upon entry to verify the Key.</li>
<li>An application restart is required after changing the API Key for the engines to utilize the new Key.</li>
</ul>
<p><strong>You must restart MCP-Dandan after changing the API Key to ensure LLM-based engines function correctly.</strong></p>
<!-- notionvc: 23151403-89ee-4644-8a2c-344d7bfedd41 --><!--EndFragment-->
</body>
</html>