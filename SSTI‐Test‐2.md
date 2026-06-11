# SSTI Test 2

Plain text with template syntax (escaped from markdown):
`{{7*7}}` should render as code

But outside code: {{7+7}}

Testing addition: {{7+7}}

Testing dollar: ${7+7}

ERB tag test: SSTI_MARKER_START<%=7*7%>SSTI_MARKER_END

Liquid test: {{ "hello" | upcase }}
