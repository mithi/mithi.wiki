## Rest
Getting paginated issues
```
https://api.github.com/repos/mithi/epic-react-exercises/issues?page=2&per_page=2

Includes:
"url": "https://api.github.com/repos/mithi/epic-react-exercises/issues/123,
"created_at": "2021-03-12T11:30:09Z",
"updated_at": "2021-03-12T11:30:09Z",
"id": 830028017,
"node_id": "MDU6SXNzdWU4MzAwMjgwMTc=",
"number": 123,
"title": "🏇🏇🏇 Refactor top-level context providers for performance",
"body": "There are currently three top level providers for handling the ui state:\r\n\r\n- theme\r\n- codeTheme\r\n- menuState\r\nBe sure to measure the performance before and after with chrome dev tools and react component profilers \r\nto make sure the changes introduced actually does make things faster... not slower.\r\n"
```
Specific Issues
```
https://api.github.com/repos/mithi/epic-react-exercises/issues/123
```