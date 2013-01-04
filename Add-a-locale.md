To add a locale, you need to add two files:

1. `config/locales/[your locale].yml`
2. `vendors/assets/javascripts/monologue/bootstrap-datepicker-[your locale].js`
3. add `//= require monologue/bootstrap/bootstrap-datepicker-[your locale]` in `app/assets/javascripts/monologue/admin/application.js`

See this pull request for an example: https://github.com/jipiboily/monologue/pull/122