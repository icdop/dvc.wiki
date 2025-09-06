## Project Code Naming Rule

	Format : tfppccr
	
	* t - project type
			P - Platform project
			R - RLT to GDS
			N - Netlist to GDS
			G - GDS tapeout
			T - Turnkey Production
	
	* f - foundry code
	
			1: TSMC
			2: UMC
			3: SMIC
			4: Global Foundries
			5: Samsung Foundry
			X: Others

	* pp - process node
	
			05: 0.500um	500nm
			06: 0.350um	350nm/250nm
			07: 0.180um	180nm
			08: 0.130um     130nm
			09: 90nm/80nm
			10: 65nm/55nm
				11 -	65G
				12 -	65LP
				15 -	55LP

			20: 45nm/40nm
				21 -	45G
				25 -	40G
				26 -	40LP
				27 -	40ULP
			30: 32nm/28nm/22nm
				31 -	28LP
				32 -	28HP
				33 -	28HPL
				34 -	28HPM
				35 -	28HPC
				36 -	28ULP
			40: 20nm
				41 -	20FF
				42 -	20FDSOI
			50: 16nm/14nm/12nm
				51 -	16FF+
				52 -	16FFC
				55 -	12FFC
			60: 10nm/8nm
				61 -	10FF
			70: 7nm/6nm
				71 -	7FF
                                75 -    6FF
			80: 5nm/4nm
                                81 -    N5P
				85 -    N4P
			90: 3nm/2nm
                                91 -    N3P
				95 -    N2P
                        A0: 18A/13A

	* cc - project count
	
			T1: CAD team testchip project
			I1: internal IP develeopment project
			01: customer project

	* r   - revision
	
			A - rev0
			B - eco1
			C - eco2 


