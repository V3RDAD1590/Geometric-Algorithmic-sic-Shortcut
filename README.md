# Geometric Algorithmic[sic] Shortcut
Public repository of experimental algorithms, property switches and tomographic views of IEEE standards developed by me.

[![DOI](https://zenodo.org/badge/1469208183.svg)](https://doi.org/10.5281/zenodo.24483262)

```
##############################################
##             IEEE 754 INTERNAL            ##

Layout:    sign(1) . exponent rung(11) . mantissa(52)
  
Rungs:     2048 = 2^11, a circle Z/2048.  rung 0 = zeroes and subnormals,
           rung 2047 = infinities and NaN.  The sign bit makes two copies,
           so the seam of the circle has FOUR points:  +0  -0  +inf  -inf
  
Bias:      1023.   1.0 = rung 1023.   2^1023 = rung 2046.   2^-1074 = rung 0, mantissa 1 (last subnormal)
Top:       2^1023 * (2 - 2^-52) = 1.7976931348623157e308 is the largest double; 2^1024 -> +inf
Bottom:    2^-1074 = 4.94e-324 is the smallest double; 2^-1075 rounds to 0; 2^-1076 = +0

The four measured ends measured:
     L   1/(2^1076)   = +0          (division reaches zero)
     L   1/(2^-1076)  = +inf        (division reaches infinity)
     R   1*(2^-1076)  = +0          (multiplication reaches zero)
     R   1*(2^1076)   = +inf        (multiplication reaches infinity)
     
     L<==>R:  -2^-1076 = -0  (the sign survives the fall)   -2^1076 = -inf
            +0 == -0 is TRUE, but 1/+0 = +inf and 1/-0 = -inf
            inf - inf = NaN [holes];  1/inf = +0;  1/-inf = -0

Two-way involution (Klein four-group {id, neg, rec, neg.rec}):
   point   neg(x=-x)   rec(x=1/x)   neg.rec
   +0      -0          +inf         -inf
   -0      +0          -inf         +inf
   +inf    -inf        +0           -0
   -inf    +inf        -0           +0
   neg = left/right,  rec = up/down (UN4 = reciprocal side, ON4 = multiply side)

Direction:
   DOWN from +n  -> +0        coming UP from -n   -> -0
   UP from +n     -> +inf      going DOWN from -n  -> -inf
   [My 2021 sketch's "two zeroes, two infinities", indexed by direction == IEEE's which is indexed by sign.]

Loop Orbit: [4PiR,1Return]

Integer tropical complement:  int8  127 + 1 = -128
   S, UP   from +3 on Z/16:  +3 +4 +5 +6 +7 -8 -7 -6 -5 -4 -3 -2 -1 +0   (sign flips at the wrap, arrives at 0 from below)
   J, DOWN from +3 on Z/16:  +3 +2 +1 +0 -1 -2 -3 -4 -5 -6 -7 -8 +7 ... (sign flips at 0, arrives at the wrap from above)
Logical shift  1<<62 = 4611686018427387904;  x<<k = x*2^k with the mantissa untouched.

Drawn in 2021
$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
##############################################
##             IEEE 802 INTERNAL            ##

Layout:    dst(48) . src(48) . [tag: TPID 0x8100(16) . PCP(3) . DEI(1) . VID(12)] . EtherType(16) . load(46..1500) . FCS(32)
           on the wire before it: preamble(56) . SFD(8);  after it: a silence of 96 bit times

Rungs:     4096 = 2^12, a circle Z/4096 (the VID).  VID 0 = priority tag only (no VLAN),
           VID 4095 = reserved.  The first octet of a MAC holds two bits, I/G and U/L:
           two copies of two, so the seam of the address holds FOUR kinds:
           unicast.global   unicast.local   multicast.global   multicast.local

Seam:      EtherType <= 0x05DC (1500) = a LENGTH  (L, UP, S)
           EtherType >= 0x0600 (1536) = a TYPE    (R, DOWN, J)
           0x05DD..0x05FF (1501..1535) = the hole: read as neither   [where NaN sits]
Top:       load 1500 (frame 1518; 1522 with a tag).  Past it the frame is a jumbo (~9000): outside the standard
Bottom:    load 46 (frame 64).  Shorter, the sender fills it with zeros: an empty frame is still 64 on the wire

The four measured ends:
     L   0x0000         = a frame that counts no bytes      (length reaches zero)
     L   0x05DC = 1500  = a frame that counts all it may    (length reaches full)
     R   0x0600 = 1536  = the first name                    (type begins)
     R   0xFFFF         = reserved                          (type reaches the full end)

     the address line:
         00:00:00:00:00:00       = no one       (never a sender)
         FF:FF:FF:FF:FF:FF       = everyone     (broadcast: every bit set, I/G = 1 and U/L = 1)
         01:80:C2:00:00:00..0F   = the switch itself (read by the bridge, never passed on)
         x2: x6: xA: xE: ...     = local unicast (I/G = 0, U/L = 1): free for one's own hosts

Two-way involution (Klein four-group {id, ig, ul, ig.ul}) on bits 0 and 1 of the first octet:
   point              ig                 ul                 ig.ul
   unicast.global     multicast.global   unicast.local      multicast.local
   unicast.local      multicast.local    unicast.global     multicast.global
   multicast.global   unicast.global     multicast.local    unicast.local
   multicast.local    unicast.local      multicast.global   unicast.global
   ig = one / many (up/down),  ul = given / made (left/right: S / J)
   sign of a corner = the product:  global.unicast -n,  local.unicast +n,  global.multicast +n,  local.multicast -n

Direction:
   octets go out first one first;  the bits of each octet go out LOWEST first
   so I/G is the first bit on the wire: "one or many" is said before anything else
   the FCS alone goes out highest bit first: the one field read the other way

The register already inside:
   FCS = CRC-32, x^32+x^26+x^23+x^22+x^16+x^12+x^11+x^10+x^8+x^7+x^5+x^4+x^2+x+1  (0x04C11DB7)
   linear, like the skin: it catches a broken frame, it hides nothing.  A frame whose remainder is wrong is dropped

Priority:  PCP Z/8, and the order is not the count:  1 = background, BELOW 0 = best effort, then 2 .. 7 upward
   the bottom of the ladder is rung 1;  rung 0 sits one above it

Loop Orbit: [ yours ]

Integer tropical complement:  VID 4095 + 1 = 0 (12 bits);  PCP 7 + 1 = 0 (3 bits)
   S, UP   from 4093 on Z/4096:  4093 4094 [4095] [0] 1 2 3 ...    (crosses the full end, then the empty end)
   J, DOWN from 2    on Z/4096:  2 1 [0] [4095] 4094 4093 ...       (crosses the empty end, then the full end)

Clos on it:  EtherType 0x88B5 (0x88B6 beside it): the IEEE's local experimental pair, on the R side
   load length: dealt by the register, never filled:  46 .. [two rotations: his limit, to set]

by Dandy
by t.me/
 ██▒   █ █████▓▓  ██▀███  ▓█████▄  ▄▄▄      ▓█████▄ 
▓██░   █ ▀   █▓▒ ▓██ ▒ ██▒▒██▀ ██▌▒████▄    ▒██▀ ██▌
 ▓██  █▒   ███▒░ ▓██ ░▄█ ▒░██   █▌▒██  ▀█▄  ░██   █▌
  ▒██ █░ ▄  █▓▒░ ▒██▀▀█▄  ░▓█▄   ▌░██▄▄▄▄██ ░▓█▄   ▌
   ▒▀█░  ████▒░ ▒░██▓ ▒██▒░▒████▓  ▓█   ▓██▒░▒████▓ 
   ░ ▐░   ░▒ ░░ ░░ ▒▓ ░▒▓░ ▒▒▓  ▒  ▒▒   ▓▒█░ ▒▒▓  ▒ 
   ░ ░░    ░ ░  ░  ░▒ ░ ▒░ ░ ▒  ▒   ▒   ▒▒ ░ ░ ▒  ▒ 
     ░░    ░       ░░   ░  ░ ░  ░   ░   ▒    ░ ░  ░ 
      ░    ░    ░   ░        ░          ░  ░   ░    
     ░                     ░                 ░     

```
