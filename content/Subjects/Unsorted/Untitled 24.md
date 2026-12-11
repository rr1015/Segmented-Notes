```js
// Your JavaScript code
document.querySelectorAll('.markdown-preview-view table td, .table-editor td').forEach(td => {
  if (td.innerText.includes("positive")) {
    td.classList.add('text-center');
  }
});
