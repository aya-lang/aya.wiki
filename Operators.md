
<h2>Basic Operators</h2><br/>
<table border=1>
	<thead><tr><th>name</th><th>types</th><th>info</th><th>overload</th></tr></thead>
	<tr><td>!</td><td>N|C</td><td>N: 1-N (logical not, complementary probability)<br />C: swap case</td><td>new</td></tr>
	<tr><td>#</td><td>LA#A</td><td>LA#A: map</td><td></td></tr>
	<tr><td>$</td><td>S|L|N</td><td>S|L: sort least to greatest<br />N: bitwise not</td><td>sort</td></tr>
	<tr><td>%</td><td>NN|BN</td><td>NN: mod<br />BN: repeat B N times</td><td>mod/rmod</td></tr>
	<tr><td>&</td><td>NN|SS</td><td>NN: bitwise and<br />SS: list all expressions matching the regex</td><td>and/rand</td></tr>
	<tr><td>*</td><td>NN</td><td>NN: multiply</td><td>mul/rmul</td></tr>
	<tr><td>+</td><td>NN|CC|SA|AS</td><td>NN|CC: add<br />SA|AS: append string</td><td>add/radd</td></tr>
	<tr><td>-</td><td>NN|CC</td><td>NN|CC: subtract</td><td>sub/rsub</td></tr>
	<tr><td>/</td><td>NN</td><td>NN: divide</td><td>div/rdiv</td></tr>
	<tr><td>:</td><td>L:B|LN:E|LN:A</td><td>L:B: map<br />LN:E: apply block to item at index N<br />LN:A: set index</td><td></td></tr>
	<tr><td>;</td><td>A</td><td>A: pop and discard</td><td></td></tr>
	<tr><td>&lt;</td><td>NN|CC|SS</td><td>NN|CC|SS: less than</td><td>lt</td></tr>
	<tr><td>=</td><td>AA</td><td>AA: equality</td><td>eq</td></tr>
	<tr><td>&gt;</td><td>NN|CC|SS</td><td>NN|CC|SS: greater than</td><td>gt</td></tr>
	<tr><td>?</td><td>AA</td><td>AA: if A1, then A2. If A2 is block, execute it</td><td></td></tr>
	<tr><td>@</td><td>AAA</td><td>AAA: rotates the top three elements on the stack [abc-&gt;bca]</td><td></td></tr>
	<tr><td>A</td><td>A</td><td>A: wrap in list</td><td></td></tr>
	<tr><td>B</td><td>N|C|L</td><td>N|C: increment<br />L: uncons from front</td><td>inc</td></tr>
	<tr><td>D</td><td>ALN</td><td>ALN: set index</td><td>setindex</td></tr>
	<tr><td>E</td><td>N|L|S</td><td>N: 10^N<br />L|S: length</td><td>len</td></tr>
	<tr><td>F</td><td>LB</td><td>LB: fold from right to left</td><td></td></tr>
	<tr><td>G</td><td>S|N</td><td>S: read a string from a filename or URL<br />N: isprime</td><td></td></tr>
	<tr><td>H</td><td>SNN|LNN|NNN</td><td>SNN|LNN|NNN: convert base of N|S|L from N1 to N2</td><td></td></tr>
	<tr><td>I</td><td>LL|LN|LB</td><td>LL|LN: get index<br />LB: filter</td><td>getindex</td></tr>
	<tr><td>K</td><td>LL|LA|AL|AA</td><td>LL: concatenate lists (modify list 1)<br />LA|AL: add to list (modify list)<br />AA: create list [ A A ]</td><td></td></tr>
	<tr><td>L</td><td>AN|NL|LL</td><td>AN: create list by repeating A N times<br />NL|LL: reshape</td><td></td></tr>
	<tr><td>N</td><td>SS|LA|DJ|DS</td><td>SS|LA: return index of first occurance, -1 if not found<br />DJ|DS: contains key</td><td></td></tr>
	<tr><td>P</td><td>A</td><td>A: to string</td><td>str</td></tr>
	<tr><td>Q</td><td>N|L</td><td>N: N&gt;0: random number 0-N, N&lt;0: random number N-0, N=0: any int<br />L: random choice</td><td>random</td></tr>
	<tr><td>R</td><td>N|C|L</td><td>N|C: range [1, 2 .. N]<br />L: len L = 2: range [N1, N1+1, ..., N2], len l = 3: range [N1, N2, ..., N3]</td><td>range</td></tr>
	<tr><td>S</td><td>L</td><td>L: sum (fold using +)</td><td></td></tr>
	<tr><td>T</td><td>N</td><td>N: negate</td><td>negate</td></tr>
	<tr><td>U</td><td>L</td><td>L: reverse</td><td>reverse</td></tr>
	<tr><td>V</td><td>N|C|L</td><td>N|C: increment<br />L: uncons from back</td><td>dec</td></tr>
	<tr><td>W</td><td>B|D</td><td>B: while loop (repeat as long as block returns true)<br />D: export all variables</td><td></td></tr>
	<tr><td>X</td><td>A</td><td>A: assign to global variable x and pop from stack</td><td></td></tr>
	<tr><td>Y</td><td>A</td><td>A: assign to global variable y and leave on stack</td><td></td></tr>
	<tr><td>Z</td><td>N|S</td><td>N: cast to bignum<br />S: parse to bignum</td><td></td></tr>
	<tr><td>\</td><td>AA</td><td>AA: swap top two elements on the stack</td><td></td></tr>
	<tr><td>^</td><td>NN|SS</td><td>NN: power<br />SS: levenshtein distance</td><td>pow/rpow</td></tr>
	<tr><td>_</td><td>A</td><td>A: deepcopy (duplicate)</td><td></td></tr>
	<tr><td>|</td><td>NN|SS</td><td>NN: logical or<br />SS: split S1 using regex S2</td><td>or/ror</td></tr>
	<tr><td>~</td><td>B|S|C|L</td><td>B|S|C: evaluate<br />L: dump to stack</td><td></td></tr>
</table>
<h2>Dot Operators</h2><br/>
<table border=1>
	<thead><tr><th>name</th><th>types</th><th>info</th><th>overload</th></tr></thead>
	<tr><td>.|</td><td>N</td><td>N: absolute value</td><td>abs</td></tr>
	<tr><td>.~</td><td>S|J|C</td><td>S: parse contents to a block<br />J|C: deref variable; if not a block, put contents in block</td><td></td></tr>
	<tr><td>.!</td><td>N|S</td><td>N: signum<br />S: parse if number</td><td>signum</td></tr>
	<tr><td>.$</td><td>LB</td><td>LB: sort leat to greatest by applying B to L</td><td></td></tr>
	<tr><td>.%</td><td>NN</td><td>NN: integer division</td><td>idiv/ridiv</td></tr>
	<tr><td>.&</td><td>SSS</td><td>SSS: replace all occurances of the regex S1 with S2 in S3</td><td></td></tr>
	<tr><td>.'</td><td>N|S</td><td>N|S: cast to char</td><td></td></tr>
	<tr><td>.+</td><td>NN</td><td>NN: gdc</td><td></td></tr>
	<tr><td>.-</td><td>NN|LN|LL</td><td>NN: lcm<br />LN: remove item at index N from L<br />LL: remove items at indices L1 from L2</td><td></td></tr>
	<tr><td>./</td><td>N</td><td>N: ceiling</td><td>ceil</td></tr>
	<tr><td>.;</td><td>..A</td><td>..A: clear the entire stack</td><td></td></tr>
	<tr><td>.&lt;</td><td>LN|SN|NN|SS|CC</td><td>LN: head / pad 0<br />SN: head / pad ' '<br />NN|SS|CC: lesser of</td><td>head</td></tr>
	<tr><td>.=</td><td>LL|AL|LA</td><td>LL|AL|LA: element-wise equivalence</td><td></td></tr>
	<tr><td>.&gt;</td><td>LN|SN|NN|CC|SS</td><td>LN: tail / pad 0<br />SN: tail / pad ' '<br />NN|CC|SS: greater of</td><td>tail</td></tr>
	<tr><td>.?</td><td>AAA</td><td>AAA: if A1 then A2, else A3. If A2/A3 are blocks, execute</td><td></td></tr>
	<tr><td>.@</td><td>..AN</td><td>..AN: moves the Nth item on the stack (not including N) to the top</td><td></td></tr>
	<tr><td>.A</td><td>..A</td><td>..A: wrap entire stack in a list</td><td></td></tr>
	<tr><td>.B</td><td>AL</td><td>AL: append item to the back of a list</td><td></td></tr>
	<tr><td>.D</td><td>S</td><td>S: interrupts the program and throws an error message</td><td></td></tr>
	<tr><td>.E</td><td>L</td><td>L: length, keep list on stack</td><td>len</td></tr>
	<tr><td>.F</td><td>L</td><td>L: flatten nested list</td><td></td></tr>
	<tr><td>.G</td><td>ASN</td><td>ASN: write A as a string to file located at S. N = 0, overwrite. N = 1, append</td><td></td></tr>
	<tr><td>.I</td><td>LN|LL|LB</td><td>LN|LL: index, keep list on stack<br />LB: filter, keep list on stack</td><td></td></tr>
	<tr><td>.K</td><td>BB</td><td>BB: try B1, if error, execute B2. Neither block has access to the global stack</td><td></td></tr>
	<tr><td>.N</td><td>LB</td><td>LB: return the index of the first element of L that satifies E</td><td></td></tr>
	<tr><td>.P</td><td>A</td><td>A: print to stdout</td><td></td></tr>
	<tr><td>.Q</td><td>-</td><td>-: return a random decimal from 0 to 1</td><td></td></tr>
	<tr><td>.R</td><td>N</td><td>N: range [0, 1, .., N-1]</td><td></td></tr>
	<tr><td>.S</td><td>.S</td><td>.S: returns the first element of a list. if the first element is a block, evaluate</td><td></td></tr>
	<tr><td>.T</td><td>L</td><td>L: transpose a 2d list</td><td></td></tr>
	<tr><td>.U</td><td>S</td><td>S: requests a string using a ui dialog, S is the prompt text</td><td></td></tr>
	<tr><td>.V</td><td>AL</td><td>AL: append item to back of list</td><td></td></tr>
	<tr><td>.W</td><td>D</td><td>D: export variables only if they exist in the most local scope</td><td></td></tr>
	<tr><td>.X</td><td>L</td><td>L: plots a list of numbers to a basic graph and saves the image in the plots folder</td><td></td></tr>
	<tr><td>.Z</td><td>S|C|J</td><td>S|C|J: dereference variable</td><td></td></tr>
	<tr><td>.[</td><td>L</td><td>L: promote list to more specific type if possible</td><td></td></tr>
	<tr><td>.\</td><td>N</td><td>N: floor</td><td>floor</td></tr>
	<tr><td>.]</td><td>L</td><td>L: copy list as generic list</td><td></td></tr>
	<tr><td>._</td><td>..AN</td><td>..AN: copies the Nth item on the stack to the top (not including N)</td><td></td></tr>
</table>
<h2>Colon Operators</h2><br/>
<table border=1>
	<thead><tr><th>name</th><th>types</th><th>info</th><th>overload</th></tr></thead>
	<tr><td>:'</td><td>C</td><td>C: ord (cast to int)</td><td></td></tr>
	<tr><td>:&lt;</td><td>NN|CC|SS</td><td>NN|CC|SS: less then or equal to</td><td>leq</td></tr>
	<tr><td>:&gt;</td><td>NN|CC|SS</td><td>NN|CC|SS: greater than or equal to</td><td>geq</td></tr>
	<tr><td>:C</td><td>J</td><td>J: convert symbol to string name</td><td></td></tr>
	<tr><td>:D</td><td>ASD|AJD</td><td>ASD|AJD: set dict index</td><td></td></tr>
	<tr><td>:E</td><td>D</td><td>D: number or items in a dict</td><td></td></tr>
	<tr><td>:I</td><td>DS|DJ</td><td>DS|DJ: get dict item from key</td><td></td></tr>
	<tr><td>:K</td><td>D</td><td>D: return a list of keys as symbols</td><td></td></tr>
	<tr><td>:P</td><td>A</td><td>A: println to stdout</td><td></td></tr>
	<tr><td>:R</td><td>-</td><td>-: readline from stdin</td><td></td></tr>
	<tr><td>:S</td><td>SC</td><td>SC: convert to symbol</td><td></td></tr>
	<tr><td>:T</td><td>A</td><td>A: type of (returns a symbol)</td><td></td></tr>
	<tr><td>:V</td><td>D</td><td>D: return a list of values</td><td></td></tr>
	<tr><td>:Z</td><td>N</td><td>N: sleep (milliseconds)</td><td></td></tr>
	<tr><td>:_</td><td>..AN</td><td>..AN: copies the first N items on the stack (not including N)</td><td></td></tr>
	<tr><td>:|</td><td>LL</td><td>LL: remove all elements in L2 from L1</td><td></td></tr>
	<tr><td>:~</td><td>L</td><td>L: remove duplicates</td><td></td></tr>
</table>