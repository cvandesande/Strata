# Arc B390 branch notes

Experimental. Tested on one laptop only: Arc B390 (Panther Lake), Windows 11, NemoChonk-Nano-95B-A7B Compact,
merged with Strata commit 464a7bde8 (first developed on 7c98495). Written with AI help. Not part of upstream Strata.

## 4-bit trunk (off by default)

    NCSY_TRUNK_S4=1
    NCSY_TRUNK_S4_SKIP=output.weight,shared_experts

Requantizes the int8 trunk matrices to 4 bits at load, except names matching the skip list.

Measured on the 7c98495 build against the 8-bit trunk, no drafter: about 20.4 vs 17.3 tok/s decode (+18%).
Same top-1 token on 96.2% of 629 positions (KL 0.021). One comparison, not a quality evaluation.
