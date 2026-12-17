Usage

.\katrinakaif.ps1 'CORP/alice:Password123!@10.10.10.10'
.\katrinakaif.ps1 'CORP/alice@10.10.10.10' -hashes ':2b576acbe6bcfda7294d6bd18041b8fe'
.\katrinakaif.ps1 'CORP/alice:Password123!@10.10.10.10' -file cmds.txt

If EPM is blocked/filtered and the manual pipe fallback can't connect, point it straight at the RPC TCP port:

$env:KATRINAKAIF_TCP = '127.0.0.1:49664'
.\katrinakaif.ps1 'CORP/alice:Password123!@127.0.0.1'

Testing performed
