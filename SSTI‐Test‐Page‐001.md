# SSTI Test Page

Testing template injection:
- Jinja2/Twig: {{7*7}}
- ERB: <%= 7*7 %>
- Dollar: ${7*7}
- Hash: #{7*7}
- Expression: ${{7*7}}

Math test: a{{7*7}}b should show a49b if vulnerable
ERB test: x<%= 7*7 %>y should show x49y if vulnerable
