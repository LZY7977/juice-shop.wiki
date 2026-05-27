# Gollum Include Path Traversal Test

Testing Gollum include syntax with path traversal:

[[include:../../../etc/passwd]]

[[include:../../../../etc/passwd]]

[[include:..%2F..%2F..%2Fetc%2Fpasswd]]

[[_TOC_]]

Testing links with traversal:

[[../../../etc/passwd]]

[[../../../.git/config]]

[[../../../.env]]

End of test.
