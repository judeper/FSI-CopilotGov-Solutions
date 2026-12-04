# Troubleshooting

## Configuration Issues

### Configuration file not found

If the script reports `Configuration file not found`, confirm that the selected tier file exists under `config/` and that the working directory is the solution root.

### Missing required fields

If `Test-GmgConfiguration` reports missing fields, compare the tier JSON file with the repository baseline and restore the missing keys. The required fields are listed in `scripts/GmgConfig.psm1`.

## Script Issues

### PowerShell parse error

Run the parse check command from the README to confirm script integrity:

```powershell
Get-ChildItem scripts\*.ps1 | ForEach-Object {
    $tokens = $null; $errors = $null
    [System.Management.Automation.Language.Parser]::ParseFile($_.FullName, [ref]$tokens, [ref]$errors)
    if ($errors) { "FAIL: $($_.Name): $errors" } else { "OK: $($_.Name)" }
}
```

### Script reports representative sample data

This is expected. v0.1.3 is documentation-first. Live integration with Microsoft Graph, Microsoft Purview, Microsoft Foundry, Azure OpenAI, Azure AI Content Safety, or Sentinel is deferred.

## Evidence Issues

### SHA-256 mismatch

A SHA-256 mismatch indicates the JSON file changed after the companion sidecar was written.

- Re-run `scripts\Export-Evidence.ps1` to regenerate the artifact and its sidecar.
- Do not edit exported JSON files by hand after the sidecar is written.

### Output path errors

If export fails because the output path is invalid:

- Confirm the deployment account can create directories in the target path.
- Use a local or approved network path with stable write access.

## Regulatory Mapping Questions

### Does the revised model risk management guidance cover generative AI?

No. The revised guidance does not cover generative AI or agentic AI models, so GMG helps a firm document how it applies model-risk discipline to Copilot, Microsoft Foundry, Azure OpenAI, and approved provider model deployments under its own model risk management policy. OCC Bulletin 2011-12 was rescinded, and Federal Reserve SR 11-7 was superseded, on 17 April 2026. Both were replaced by revised interagency model risk management guidance (OCC Bulletin 2026-13; Federal Reserve SR 26-2). That guidance states that generative AI and agentic AI models are not within its scope.

### Does running GMG satisfy a model risk management obligation?

No. GMG helps a firm document model inventory, validation, ongoing monitoring, and guardrail review for in-scope generative AI models under its own model risk management policy, but it does not on its own satisfy any regulatory obligation. The firm's model risk officer and validation team must perform their own validation work and review.

## Common Error Messages

| Error Message | Likely Cause | Resolution |
|---------------|--------------|------------|
| `Configuration file not found` | Tier JSON file path is wrong or missing | Confirm the selected tier file exists under `config/` |
| `GMG configuration is missing required fields` | JSON edited without preserving mandatory keys | Compare with repository baseline and restore missing properties |
| `Hash file not found` | Evidence package was moved or edited after export | Re-export the evidence package |
