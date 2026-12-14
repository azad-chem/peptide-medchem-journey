Can a 1,000+ Da cyclic peptide actually cross a cell membrane passively?

​To test where beyond-Rule-of-5 macrocycles cross the permeability boundary, I analyzed experimental PAMPA permeability (log Pe) data from CycPeptMPDB against computed physicochemical descriptors in Python and RDKit.

The data points to a clear structural ceiling:
​1. H-Bond Donor Cutoff (≤ 4): Cyclic peptides maintaining 4 or fewer exposed hydrogen-bond donors, typically achieved through strategic backbone N-methylation and intramolecular hydrogen bonding, consistently show higher passive membrane permeability (log Pe ≥ -6.0).
​2. The Desolvation Penalty: Above 5 to 6 exposed H-bond donors, hydration shell energy dominates and passive permeation drops sharply, even when the peptide backbone is macrocyclized.
