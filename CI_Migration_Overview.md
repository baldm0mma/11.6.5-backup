# Grafana CI Migration Backport - Project Overview

## 🎯 Mission Overview

**Project**: Migrate 5 release branches from Drone CI to GitHub Actions using enhanced 7-phase methodology
**Target Branches**: release-12.0.3 ✅, release-11.6.4, release-11.5.7, release-11.4.7, release-11.3.9  
**Total Migrations**: 10 (5 branches × 2 repositories)
**Repositories**: grafana/ (OSS) and grafana-enterprise/ (Enterprise)
**Methodology**: Proven 7-phase systematic approach with comprehensive ARM/v7 Docker build validation

## ✅ Completed Migrations

### Release-12.0.3 - MERGED & PRODUCTION READY ✅

**Status**: Both OSS and Enterprise repositories fully migrated and deployed to production
**Duration**: ~45 hours total (including ARM/v7 resolution)
**Success Rate**: 100% - All CI infrastructure functional including ARM/v7 Docker builds

#### Key Accomplishments
- ✅ **All 7 phases complete** for both repositories
- ✅ **ARM/v7 Docker Build Complete Resolution**: CGO cross-compilation, Docker base images, and make drone target fixes
- ✅ **Production Deployment Successful**: GitHub Actions workflows active and functional
- ✅ **Wire infrastructure architectural mismatch resolved**
- ✅ **External infrastructure dependencies fixed** (musl.cc → dl.grafana.com/ci)
- ✅ **Dual E2E architecture implemented** (new runner + legacy script)
- ✅ **Scripts migration proven successful** with repository-specific approaches
- ✅ **Both Drone CI and GitHub Actions coexisting** successfully
- ✅ **Zero post-merge issues detected**

#### Production Validation Results
- **Build Platforms**: All architectures working (AMD64, ARM64, ARM/v7) × all variants (Alpine, Ubuntu)
- **CI/CD Pipelines**: Validated with real workloads
- **Tag Release Builds**: rgm-tag-prerelease pipeline functional with GitHub App token fixes
- **Cross-repo Dependencies**: Enterprise builds correctly against updated OSS infrastructure

## ⏳ Remaining Migrations

### Release-11.6.4 (CI Cleanup In Progress)
**Status**: **5 of 7 Phases Complete** ✅✅✅✅✅⏳⏳ - CI cleanup in progress before Phase 7
**Branch**: `baldm0mma/migrate_11.6.4` (both OSS and Enterprise)
**Major Achievements**: 
- Complete infrastructure migration (Phases 1-6) 
- **8 CI workflow failures resolved** (9 commits) with systematic debugging approach
- **Critical Discoveries**: Enterprise API workflow, dependency timing effects, Dockerfile tool modules
**Current Progress**: Significant CI progress made - additional CI issues require resolution before Phase 7
**Estimated Remaining**: Complete CI cleanup, then Go version update (1.24.4 → 1.24.5) and ARM/v7 validation

### Release-11.5.7, Release-11.4.7, Release-11.3.9
**Status**: Queued for systematic migration
**Total Estimated Effort**: 12-20 hours (significantly reduced due to production-validated solutions from release-12.0.3 and comprehensive methodology with enterprise workflow from release-11.6.4)

## 📊 Progress Summary

**Completed**: 1/5 release branches (20%) - MERGED & PRODUCTION READY ✅
**In Progress**: release-11.6.4 (Phase 7 Ready) - 5/7 phases complete, proven methodology validated
**Remaining**: 3/5 release branches (60%) - Using proven 7-phase methodology
**Success Framework**: 100% success rate for release-12.0.3 including all ARM/v7 Docker builds

## 🏗️ Enhanced 7-Phase Methodology

### Core Phases
1. **Analysis & Preparation** - Environment setup and difference analysis
2. **Core Infrastructure Migration** - Daggerbuild package and wire infrastructure  
3. **GitHub Actions Migration** - Complete workflow replacement with branch trigger fixes
4. **Enterprise Infrastructure Updates** - Scripts and workflow updates
5. **Infrastructure Gap Resolution** - Dependencies and external infrastructure fixes
6. **E2E Infrastructure Evaluation** - Dual system backport and environment validation
7. **ARM/v7 Build Validation + Go Version Update** - CGO cross-compilation, Docker image fixes, and Go version alignment (ENHANCED)

### Success Criteria Per Phase
- **Phase 1**: Clean git working tree, all conflicts resolved
- **Phase 2**: Backend builds successful (`make build`)
- **Phase 6**: E2E runner builds (`CGO_ENABLED=0 go build -o ./e2e-runner ./e2e/`)
- **Phase 7**: ARM/v7 Docker builds working, all pipeline issues resolved
- **Completion**: Both Drone CI and GitHub Actions functional

## 🎯 Critical Success Patterns (From Release-12.0.3)

### Essential Cherry-picks
- **Core**: `13f4cf162eb` ("CI: move grafana-build into pkg/build")
- **Infrastructure**: `8a11a9bd6de` ("CI: mirror some CI dependencies")

### Release-12.0.3 Success Commits (PRODUCTION VALIDATED)
**OSS Repository:**
- **Massive CI/infra migration**: `dc6bd2a20abb2718ee2a3878fb06990218ab66ca` (40K+ line changes)
- **rgm-tag build fix**: `481751c1455a8c8e36dcab2eaed115d37db5b7ac` (GitHub App + bash fixes)  
- **Dependencies fix**: `b6513f5273c2f3cdab958d47c57789a0c5d03def` (hybrid dependency approach)

**Enterprise Repository:**
- **Massive CI/infra migration**: `e4a5e0d466ef9412ed1ff7d4ac4a20fb2db4b92d` (comprehensive enterprise migration)

### Key Technical Solutions
- **Wire Infrastructure**: Enhanced tool + committed OSS wire file + build constraints
- **External Dependencies**: Always use `dl.grafana.com/ci` infrastructure
- **Dual E2E Systems**: Backport both new runner AND legacy run-suite script
- **Environment Variables**: Use `DISABLE_SCENES=true` for old arch E2E tests
- **Branch Triggers**: Always use `[main, release-*.*.*]` pattern
- **ARM/v7 Docker Builds**: Complete resolution with three fixes:
  1. CGO cross-compilation: Use `dagger run go run` instead of `go run`
  2. Docker base images: Use actual image names from `images.star` 
  3. Make drone target: Add `--max-execution-steps 100000` parameter

### Critical Gotchas Avoided
- ❌ Never revert entire package.json to main (breaks workspace)
- ❌ Never replace main branch triggers (use additive approach)
- ❌ Never skip external infrastructure fixes (causes timeout failures)
- ❌ Never backport experimental E2E features (stability policy)
- ❌ Never assume `rgm-tag-prerelease` works without GitHub App token generation step
- ❌ Never forget to install `bash` in Alpine containers for scripts with bash shebangs

## 🚀 Strategic Insights Gained

### Migration Strategy Framework
- **Three-option decision matrix**: wholesale/cherry-pick/selective reversion
- **Architectural compatibility validation**: E2E system evolution and branch compatibility
- **Complete system migration**: Prevents missed follow-ups
- **Coordinated copy strategy**: Copy .github + pkg/build from same pre-experimental commit

### Infrastructure Dependencies
- **External dependency management**: Complete system migration prevents missed follow-ups
- **Cross-compilation environment**: ARM/v7 builds require containerized environment
- **Module resolution**: Workspace-wide dependency synchronization procedures
- **Production tag builds**: Post-merge validation of complete pipeline functionality

### Enterprise Development Artifacts
- **Validation against main branch**: Remove enterprise-only files from OSS
- **Go module management**: Workspace-wide dependency synchronization
- **Scripts configuration**: Complete replacement prevents conflicting pipeline files

### Go Module Dependency Resolution (NEW)
- **Go resolution hierarchy**: Replace directives (🥇) → Workspace modules (🥈) → External dependencies (🥉)
- **Replace directive definition**: `replace [module] => [local-path]` forces Go to use local code instead of external
- **Workspace limitation discovered**: External dependencies can override workspace modules during `go mod tidy`
- **Hybrid dependency strategy**: Maintain both external dependencies AND replace directives for optimal compatibility
- **External consumer support**: External dependencies enable imports like `grafana/grafana@v12.0.3` by external projects
- **Local development priority**: Replace directives ensure workspace modules override external dependencies during development
- **Replace directive precedence**: Go prioritizes replace directives over external dependencies in local builds
- **Dependency organization**: External consumer dependencies belong in commented "This needs to be here for other projects" section
- **Enterprise wire artifacts**: Remove auto-generated enterprise wire files from OSS branches
- **Dual validation strategy**: Test both `go build` (workspace-friendly) and `go mod tidy` (external resolution) plus external import scenarios

## 📋 Quality Gates and Validation

### Technical Validation Framework
- **Comprehensive post-migration validation**: All architectures must be validated
- **Rollback strategies**: Documented procedures for each phase
- **Local testing priority**: Always test compilation locally before assuming configuration issues
- **Cross-platform validation**: AMD64, ARM64, ARM/v7 all building successfully

### Production Readiness Criteria
- **CI Coexistence**: Both Drone CI and GitHub Actions functional
- **Build Platforms**: All architectures working across all variants
- **Pipeline Functionality**: Tag release builds validated
- **Cross-repo Dependencies**: Enterprise builds correctly against OSS updates

## 📚 Reference Documentation

### Technical Implementation
- **CI_Migration_Technical_Guide.md** - Complete step-by-step procedures for all phases
- **CI_Migration_Troubleshooting.md** - All discovered issues, solutions, and debugging approaches

### Key Insights
- **Production validation reduces future effort**: Proven solutions significantly reduce remaining work
- **Repository-specific approaches required**: OSS and Enterprise have intentionally different CI structures  
- **ARM/v7 builds are critical**: All architectures must be validated for production readiness
- **External infrastructure reliability**: Always prefer Grafana-controlled infrastructure

## 🎯 Next Steps

1. **Immediate**: Begin release-11.6.4 migration using proven 7-phase methodology
2. **Systematic**: Apply enhanced methodology to remaining release branches
3. **Validation**: Confirm each branch meets production readiness criteria
4. **Documentation**: Update progress as each branch completes

**Confidence Level**: HIGH ✅ - All critical issues identified and resolved in production 
