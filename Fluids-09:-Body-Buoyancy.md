# Fluid Simulation for Video Games (part 9) <sub><sup>[PDF](https://github.com/mijagourlay/VorteGrid/blob/master/Documents/FluidsForGames_Pt09-BodyBuoyancy.pdf)</sup></sub>

By Dr. Michael J. Gourlay

# ![](Images\09\media\image1.png)

# Archimedes’ Principle: Body Buoyancy

Any object wholly or partially immersed in a fluid is buoyed up by a
force equal to the weight of the fluid displaced by the object. This is
*Archimedes’ Principle.*

This article—the ninth in a series—describes how to approximate buoyant
and gravitational forces on a body immersed in a fluid with varying
density. Part 1 summarized fluid dynamics; part 2 surveyed fluid
simulation techniques, and
[part 3](http://software.intel.com/en-us/articles/fluid-simulation-for-video-games-part-3/)
and
[part 4](http://software.intel.com/en-us/articles/fluid-simulation-for-video-games-part-4/)
presented a vortex–particle fluid simulation with two-way fluid–body
interactions that runs in real time.
[Part 5](http://software.intel.com/en-us/articles/fluid-simulation-for-video-games-part-5/)
profiled and optimized that simulation code.
[Part 6](http://software.intel.com/en-us/articles/fluid-simulation-for-video-games-part-6/)
described a differential method for computing velocity from vorticity,
and
[part 7](http://software.intel.com/en-us/articles/fluid-simulation-for-video-games-part-7/)
showed how to integrate a fluid simulation into a typical particle
system. Part 8 explained how a vortex-based fluid simulation can handle
variable density in a fluid.

This article introduces features to simulation code presented in
previous articles: Now, bodies immersed within the fluid float or sink
depending on the mass of fluid the body displaces. This new feature
augments how visual effects have a two-way interaction with physical
objects in the simulation.

# The Weight of Fluid Displaced by an Object

How do you express Archimedes’ principle in a form usable by a
simulation?

This formula expresses the net force acting on a body immersed within a
fluid with constant density:

$$\\begin{matrix}
F & = & m\_{\\text{body}}g & - & \\rho\_{\\text{fluid}}V\_{\\text{body}}g \\\\
\\text{Net\\ } & & \\text{Body}\\  & & \\text{Body}\\  \\\\
\\text{Force} & & \\text{weight} & & \\text{buoyancy} \\\\
\\end{matrix}\\ $$

Here, *m<sub>body</sub>* is the mass of the body, *g* is the
acceleration caused by gravity, *ρ<sub>fluid</sub>* is the density of
the fluid, and *V<sub>body</sub>* is the volume of the body.

If the body is only partially submerged, then *V<sub>body</sub>* is the
volume of the *portion* of the body submerged, as Figure 1 shows.

Figure 2. Buoyancy of a partially submerged body

## Mass of Fluid Displaced for a Fluid with Variable Density

Although the formula above works fine for a body *fully* submerged in a
fluid with *constant* density, it needs modification for a body either
*partially* submerged or (equivalently) submerged in a fluid with
*varying* density. In that case, you effectively need to subdivide the
fluid mass displaced into multiple terms as follows:

$$\\begin{matrix}
m\_{\\text{displaced}} & = & \\rho\_{\\text{fluid},1}V\_{\\text{body},1} & + & \\rho\_{\\text{fluid},2}V\_{\\text{body},2} & + & \\ldots \\\\
\\text{Fluid\\ mass\\ } & & \\text{portion} & & \\text{portion}\\  & & \\\\
\\text{displaced} & & 1 & & 2 & & \\\\
\\end{matrix}$$

In the limit of continuous density variation, the sum above would become
an integral. But a computer simulation would have to discretize that
integral, so leave it as a sum. Figure 3 depicts a case in which the
fluid has two different density values.

Figure 2. Buoyancy of a body immersed in a fluid with two different
densities

# Adding Body Buoyancy to the Simulation

To add the effects of body buoyancy, the simulation must compute gravity
and buoyancy forces for each body. From Part 7, the simulation code
already has density, which is used to compute fluid buoyancy. The
augmented simulation presented in this article reuses that density grid
to approximate the mass of fluid displaced by the body.

The simulation code requires these modifications:

-   Add a method named BuoyBodies to FluidBodySim.

-   Call FluidBodySim::BuoyBodies from
    PclOpFluidBodyInteraction::Operate.

For simplicity, the
[code](http://software.intel.com/en-us/articles/fluid-simulation-for-video-games-part-8/LINK_TO_CODE)
for FluidBodySim::BuoyBodies samples fluid density at a fixed number of
locations within the body region and uses the average of those samples
as the average density of the fluid displaced by the body. It also
treats the body as though the volume of body associated with each sample
were the same.

**Note: **This is a drastic simplification and can be made more
sophisticated if required, but this article focuses on visual effects
and therefore assumes that the rigid body simulation needs only a modest
amount of impact from the particle system. Typically, if you want more
sophisticated rigid body physics, you would use a proper physics engine
to compute forces. In contrast, this technique is meant to tie results
from the particle system into an existing physics engine by computing a
quick-and-dirty approximation of buoyancy and feeding that force to the
physics engine via a routine like ApplyBodyForce.

void FluidBodySim::BuoyBodies( Vector&lt; Particle &gt; & particles

, const UniformGrid&lt; float &gt; & densityDeviationGrid , float
ambientFluidDensity

, const Vec3 & gravityAcceleration , const Vector&lt; RigidBody \* &gt;
& rigidBodies )

{

const size\_t numBodies = rigidBodies.Size() ;

const size\_t numParticles = particles.Size() ;

const Vec3 gravityDir = gravityAcceleration.Direction() ;

for( unsigned uBody = 0 ; uBody &lt; numBodies ; ++ uBody )

{ // For each body in the simulation...

RbSphere & rSphere = (RbSphere &) \* rigidBodies\[ uBody \] ;

// Compute profile of fluid density around body

float densityDeviationAtQueryPoint ; // fluid density at query points.

float densityDeviationSum ; // Average fluid density in region of body.

float divisor = 1.0f ;

// Sample fluid density at multiple places within the body region.

Vec3 vQueryPos = rSphere.mPosition ;

if( densityDeviationGrid.Encompasses( vQueryPos ) )

{

densityDeviationGrid.Interpolate( densityDeviationSum , vQueryPos ) ;

}

vQueryPos = rSphere.mPosition + rSphere.mRadius \* gravityDir ;

if( densityDeviationGrid.Encompasses( vQueryPos ) )

{

densityDeviationGrid.Interpolate( densityDeviationAtQueryPoint ,
vQueryPos ) ;

densityDeviationSum += densityDeviationAtQueryPoint ;

divisor += 1.0f ;

}

vQueryPos = rSphere.mPosition - rSphere.mRadius \* gravityDir ;

if( densityDeviationGrid.Encompasses( vQueryPos ) )

{

densityDeviationGrid.Interpolate( densityDeviationAtQueryPoint ,
vQueryPos ) ;

densityDeviationSum += densityDeviationAtQueryPoint ;

divisor += 1.0f ;

}

// Average fluid density samples.

const float densityAverage = densityDeviationSum / divisor +
ambientFluidDensity ;

// Approximate body buoyancy force.

const float massDisplaced = densityAverage \* rSphere.GetVolume() ;

const float bodyMass = 1.0f / rSphere.GetInverseMass() ;

// Sum buoyancy and gravity forces.

const Vec3 netForce = gravityAcceleration \* ( bodyMass - massDisplaced
) ;

rSphere.ApplyBodyForce( netForce ) ;

}

}

# Speeding Up the Simulation

Computing body buoyancy costs some CPU time (see below to see exactly
how much). To recover that cost, use Intel® Threading Building Blocks™
(TBB) to parallelize one of the other computations.

According to performance profiles, the slowest serial process is the one
that computes diffusion of vorticity, DiffuseVortonPSE. Part of that
process is embarrassingly parallel, because each vorton modified only
needs Read access to the vortons in its neighborhood.

The following steps lead to a parallelized diffusion calculation:

1.  Make a new routine called DiffuseVorticityPSESlice.

2.  Create a new class called VortonSim\_DiffuseVorticityPSE\_TBB.

3.  Change DiffuseVorticityPSE to use the refactored code.

## Parallelized Vorticity Diffusion Code

Extract the for loops from DiffuseVorticityPSE into a new routine called
DiffuseVorticityPSESlice. This routine takes start and end indices
supplied by TBB.

void VortonSim::DiffuseVorticityPSESlice( const float & timeStep

, const UniformGrid&lt; Vector&lt; unsigned &gt; &gt; & ugVortIdx ,
size\_t izStart , size\_t izEnd )

{

// Exchange vorticity with nearest neighbors

const size\_t & nx = ugVortIdx.GetNumPoints( 0 ) ;

const size\_t nxm1 = nx - 1 ;

const size\_t & ny = ugVortIdx.GetNumPoints( 1 ) ;

const size\_t nym1 = ny - 1 ;

const size\_t nxy = nx \* ny ;

const size\_t & nz = ugVortIdx.GetNumPoints( 2 ) ;

const size\_t nzm1 = nz - 1 ;

size\_t idx\[3\] ;

for( idx\[2\] = izStart ; idx\[2\] &lt; izEnd ; ++ idx\[2\] )

{ // For all points along z within a region...

...

}

}

The new class, VortonSim\_DiffuseVorticityPSE\_TBB, which calls
VortonSim::DiffuseVorticityPSESlice, takes the form of a function, as
TBB requires:

class VortonSim\_DiffuseVorticityPSE\_TBB

{

float mTimeStep ; ///&lt; Duration of time step

VortonSim \* mVortonSim ; ///&lt; VortonSim object

const UniformGrid&lt; Vector&lt; unsigned &gt; &gt; & mUgVortIdx ;
///&lt; Grid of vorton indices

public:

void operator() ( const tbb::blocked\_range&lt;size\_t&gt; & r ) const

{ // Compute subset of vorticity diffusion.

mVortonSim-&gt;DiffuseVorticityPSESlice( mTimeStep , mUgVortIdx ,
r.begin() , r.end() );

}

VortonSim\_DiffuseVorticityPSE\_TBB( float timeStep , VortonSim \*
pVortonSim

, const UniformGrid&lt; Vector&lt; unsigned &gt; &gt; & ugVortIdx )

: mTimeStep( timeStep )

, mVortonSim( pVortonSim )

, mUgVortIdx( ugVortIdx )

{}

} ;

Change DiffuseVorticityPSE to use the refactored code, via TBB’s
parallel\_for:

void VortonSim::DiffuseVorticityPSE( const float & timeStep , const
unsigned & uFrame )

{

// Phase 1: Partition vortons

// Create a spatial partition for the vortons.

// Each cell contains a dynamic array of integers

// whose values are offsets into mVortons.

UniformGrid&lt; Vector&lt; unsigned &gt; &gt; ugVortIdx( mGridTemplate )
;

ugVortIdx.Init() ;

const size\_t numVortons = mVortons.Size() ;

for( unsigned offset = 0 /\* Start at 0th vorton \*/ ; offset &lt;
numVortons ; ++ offset )

{ // For each vorton...

Vorton & rVorton = mVortons\[ offset \] ;

// Insert the vorton's offset into the spatial partition.

ugVortIdx\[ rVorton.mPosition \].PushBack( offset ) ;

}

// Phase 2: Exchange vorticity with nearest neighbors

const unsigned & nz = ugVortIdx.GetNumPoints( 2 ) ;

const unsigned nzm1 = nz - 1 ;

// Estimate grain size based on size of problem and number of
processors.

const size\_t grainSize = MAX2( 1 , nzm1 / gNumberOfProcessors ) ;

// Compute vorticity diffusion using threading building blocks

parallel\_for( tbb::blocked\_range&lt;size\_t&gt;( 0 , nzm1 , grainSize
)

, VortonSim\_DiffuseVorticityPSE\_TBB( timeStep , this , ugVortIdx ) ) ;

}

# Results

Figure 3 shows a simulation with a ball whose density lies between that
of the light fluid (at the top, colored red) and the heavier fluid (at
the bottom, colored blue).

Figure 3. Ball buoys in a density-stratified fluid

## Performance

Performance profiles reveal that the body buoyancy computation uses well
under 1 percent of the total time. Typical durations for that
computation, for these simulations, ran for only 2 microseconds per
frame on even modest hardware like a computer running an Intel®
Pentium® 4 processor running at 3.0 GHz, with significantly faster
performance on an Intel® Core™2 Duo running at 2.6 GHz.

Table 1 shows durations for various processes while running the
simulation on an Intel® Xeon® X5660 process running at 2.8 GHz.

Table 1. Run Durations for Processes on an Intel® Xeon® processor

| Threads | Buoy (ms) | Diffuse (ms) | Total (ms) |
|---------|-----------|--------------|------------|
| 1       | 0.000733  | 0.323733     | 33.6       |
| 2       | 0.000733  | 0.318233     | 19.0       |
| 3       | 0.000733  | 0.287        | 12.7       |
| 4       | 0.000733  | 0.257373     | 11.9       |
| 5       | 0.000733  | 0.218144     | 11.9       |
| 6       | 0.000733  | 0.207145     | 11.4       |

# Coming Up

Future articles will build on this installment, adding *convection*
(thermal expansion and diffusion) and *combustion* (generating heat by
chemical processes). These additions will give the code the ability to
simulate smoldering and burning.
