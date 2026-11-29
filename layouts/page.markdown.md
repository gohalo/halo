{{- $llmCfg := partial "function/llm/config.html" . -}}
{{- if $llmCfg.markdownOutput -}}
{{- partial "function/llm/markdown.html" . -}}
{{- else -}}
# {{ .Title | default site.Title }}

> URL: {{ .Permalink }}
{{- end -}}
