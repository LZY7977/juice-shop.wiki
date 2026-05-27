# Image/File Path Traversal Test

## Image references with traversal:
![test](../../../etc/passwd)
![test2](..%2F..%2F..%2Fetc%2Fpasswd)
![test3](/etc/passwd)

## File links with traversal:
[Read file](../../../etc/passwd)
[Read config](../../../.git/config)

## Gollum file syntax:
[[../../../etc/passwd|../../../etc/passwd]]
[[/etc/passwd]]

## Raw HTML with file reference:
<img src="../../../etc/passwd">
<a href="../../../etc/passwd">file</a>
<iframe src="../../../etc/passwd"></iframe>
<object data="../../../etc/passwd"></object>
