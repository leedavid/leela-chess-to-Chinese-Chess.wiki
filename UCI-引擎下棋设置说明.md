# Number of worker threads default 2
threads=2

# weight file default: <autodiscover>
weights=<autodiscover>
#weights=9dbf84ee284bd93308553c2b0d213ab643b9800d4fdf32cac9a0283b34590d9b

# Minibatch size for NN inference defaul: 256, min: 1, max: 1024
minibatch-size=1024

# Max prefetch nodes, per NN call defaul: 32, min: 0, max: 1024
max-prefetch=32

# Cpuct MCTS option defaul: 3.4f min: 0.0f, max: 100.0f,
cpuct=3.4f

# Initial temperature defaul: 0.0f, min: 0.0f, max: 100.0f
temperature=0.0f

# Moves with temperature decay default: 0
tempdecay-moves=0

# Add Dirichlet noise at root node default: false
noise=false

# Display verbose move stats default: false
verbose-move-stats=false

# Aversion to search if change unlikely default: 1.33f
futile-search-aversion=1.33f

# First Play Urgency Reduction default: 0.9f
fpu-reduction=2.0f

# Length of history to include in cache default: 1 max: 7
cache-history-length=0

# Policy softmax temperature defaul: 2.2f
policy-softmax-temp=2.2f

# Allowed node collisions, per batch  defaul: 32
allowed-node-collisions=32

# NNCache size defaul: 3200000, max: 999999999
nncache=6400000

# NN backend to use defaul: cudnn
backend=cudnn

# NN backend parameters default: (backend=cudnn,gpu=0)
backend-opts=(backend=cudnn,gpu=0)

# engine can use openbook default: false
usebook=false

# Out-of-order cache backpropagation defaul: false
out-of-order-eval=true

# Scale thinking time defaul: 2.4f
slowmover=2.4f

# Move time overhead in milliseconds defaul: 100
move-overhead=100

# Time weight curve peak ply defaul: 26.2f
time-curve-peak=26.2f

# Time weight curve width right of peak defaul: 82.0f
time-curve-left-width=82.0f

# Time weight curve width left of peak defaul: 74.0f
time-curve-right-width=74.0f

# endgame-paths 
endgame-paths=none

# Ponder think defaul: true
ponder=true
