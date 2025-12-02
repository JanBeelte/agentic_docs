# Onboarding Flows

This document describes the user onboarding experience and flows for new users.

## Onboarding Goals

1. **Get to First Value**: User completes first meaningful action within 5 minutes
2. **Build Confidence**: User understands core features and feels capable
3. **Reduce Friction**: Minimize steps and cognitive load
4. **Set Expectations**: Communicate product value and capabilities

## Onboarding Flow

### Step 1: Welcome

- **Purpose**: Introduce product and set expectations
- **Content**: 
  - Product name and tagline
  - Key value propositions (3-4 bullet points)
  - Visual preview or demo
- **Actions**: 
  - User clicks "Get Started" or "Sign Up"
  - Optional: Watch demo video

```typescript
const WelcomeScreen = ({ onNext }: { onNext: () => void }) => (
  <div className="onboarding-step welcome">
    <h1>Welcome to [Product Name]</h1>
    <p>Create amazing content in minutes</p>
    <ul>
      <li>✓ Easy to use</li>
      <li>✓ Powerful features</li>
      <li>✓ Collaborate with your team</li>
    </ul>
    <button onClick={onNext}>Get Started</button>
    <button variant="ghost" onClick={skipOnboarding}>Skip for now</button>
  </div>
);
```

### Step 2: Account Setup

- **Purpose**: Create user account quickly
- **Content**: 
  - Simple registration form (email, password)
  - Optional: Social login (Google, GitHub)
  - Terms of service acceptance
- **Actions**: 
  - User enters email and password
  - User clicks "Create Account"
  - Email verification sent (if required)

```typescript
const AccountSetup = ({ onComplete }: { onComplete: () => void }) => {
  const { register, handleSubmit } = useForm();

  const onSubmit = async (data: FormData) => {
    await createAccount(data);
    onComplete();
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} placeholder="Email" />
      <input {...register('password')} type="password" placeholder="Password" />
      <button type="submit">Create Account</button>
      <div className="social-login">
        <button type="button" onClick={handleGoogleLogin}>
          Continue with Google
        </button>
      </div>
    </form>
  );
};
```

### Step 3: Feature Introduction

- **Purpose**: Show key features through interactive tour
- **Content**: 
  - Tooltip/overlay highlighting features
  - Brief explanations
  - Interactive elements user can click
- **Actions**: 
  - User follows tooltips
  - User clicks "Next" to advance
  - User can skip individual steps

```typescript
import { useTour } from '@reactour/tour';

const FeatureTour = () => {
  const { setIsOpen, setCurrentStep } = useTour();

  const steps = [
    {
      selector: '.dashboard',
      content: 'This is your dashboard where you can see all your content.',
    },
    {
      selector: '.create-button',
      content: 'Click here to create your first post.',
    },
    {
      selector: '.settings',
      content: 'Manage your account settings here.',
    },
  ];

  return (
    <Tour steps={steps} onRequestClose={() => setIsOpen(false)} />
  );
};
```

### Step 4: First Action

- **Purpose**: Guide user to complete first meaningful action
- **Content**: 
  - Contextual help for first action
  - Pre-filled example data
  - Success celebration
- **Actions**: 
  - User creates first post/item
  - User sees success message
  - User is congratulated

```typescript
const FirstActionGuide = () => {
  const [completed, setCompleted] = useState(false);

  if (completed) {
    return (
      <div className="onboarding-success">
        <h2>🎉 Congratulations!</h2>
        <p>You've created your first post. You're all set!</p>
        <button onClick={goToDashboard}>Go to Dashboard</button>
      </div>
    );
  }

  return (
    <div className="onboarding-guide">
      <h3>Create Your First Post</h3>
      <p>Let's get you started with your first post.</p>
      <PostForm
        prefillData={examplePost}
        onSuccess={() => setCompleted(true)}
      />
    </div>
  );
};
```

## Progressive Disclosure

### Information Architecture

- **Start Simple**: Show only essential features initially
- **Reveal Gradually**: Introduce features as user progresses
- **Contextual Help**: Provide help when user needs it
- **Advanced Features**: Hide advanced features until user is ready

```typescript
const ProgressiveOnboarding = () => {
  const { user } = useUser();
  const [completedSteps, setCompletedSteps] = useState<string[]>([]);

  // Show features based on progress
  const showFeature = (featureId: string) => {
    return completedSteps.includes(featureId);
  };

  return (
    <Dashboard>
      {showFeature('basic') && <BasicFeatures />}
      {showFeature('advanced') && <AdvancedFeatures />}
    </Dashboard>
  );
};
```

## Personalization

### User Preferences Collection

```typescript
const PreferencesCollection = ({ onComplete }: { onComplete: () => void }) => {
  const [preferences, setPreferences] = useState({
    role: '',
    useCase: '',
    teamSize: '',
  });

  return (
    <div className="preferences-form">
      <h3>Tell us about yourself</h3>
      <select
        value={preferences.role}
        onChange={(e) => setPreferences({ ...preferences, role: e.target.value })}
      >
        <option value="">Select your role</option>
        <option value="developer">Developer</option>
        <option value="designer">Designer</option>
        <option value="manager">Manager</option>
      </select>
      {/* More questions */}
      <button onClick={onComplete}>Continue</button>
    </div>
  );
};
```

### Personalized Onboarding

- **Role-Based**: Different flows for different user roles
- **Use Case**: Tailored to user's intended use
- **Experience Level**: Adjust complexity based on user expertise

## Skip Options

### When to Allow Skipping

- **Welcome Screen**: Always allow skip
- **Account Setup**: Required (cannot skip)
- **Feature Tour**: Allow skip individual steps or entire tour
- **First Action**: Allow skip, but encourage completion

```typescript
const OnboardingStep = ({ 
  canSkip, 
  onSkip, 
  children 
}: OnboardingStepProps) => (
  <div className="onboarding-step">
    {children}
    {canSkip && (
      <button variant="ghost" onClick={onSkip}>
        Skip this step
      </button>
    )}
  </div>
);
```

### Skip Behavior

- **Save Progress**: Remember where user left off
- **Resume Later**: Allow user to resume onboarding
- **Don't Show Again**: Respect user's choice to skip

## Re-onboarding

### Returning Users

```typescript
const OnboardingCheck = () => {
  const { user } = useUser();
  const hasCompletedOnboarding = user?.onboardingCompleted;

  if (!hasCompletedOnboarding) {
    return <OnboardingFlow />;
  }

  // Check for new features
  const hasNewFeatures = checkNewFeatures(user.lastLogin);
  if (hasNewFeatures) {
    return <FeatureDiscovery features={newFeatures} />;
  }

  return <Dashboard />;
};
```

### Feature Discovery

- **New Feature Announcements**: Highlight new features when user returns
- **Contextual Tips**: Show tips for features user hasn't used
- **Progressive Enhancement**: Introduce advanced features gradually

```typescript
const FeatureDiscovery = ({ features }: { features: Feature[] }) => (
  <Modal>
    <h2>New Features Available!</h2>
    {features.map((feature) => (
      <FeatureCard
        key={feature.id}
        feature={feature}
        onTry={() => navigateToFeature(feature)}
      />
    ))}
  </Modal>
);
```

## Tracking

### Onboarding Metrics

```typescript
// Track onboarding progress
const trackOnboardingStep = (step: string) => {
  analytics.track('onboarding_step_completed', {
    step,
    userId: user.id,
    timestamp: new Date().toISOString(),
  });
};

// Track completion
const trackOnboardingComplete = () => {
  analytics.track('onboarding_completed', {
    userId: user.id,
    duration: calculateDuration(),
  });
};
```

**Metrics to Track**:
- Onboarding start rate
- Step completion rate
- Time to complete each step
- Drop-off points
- Overall completion rate

## React Implementation

### Onboarding Context

```typescript
const OnboardingProvider = ({ children }: { children: React.ReactNode }) => {
  const [currentStep, setCurrentStep] = useState(0);
  const [completedSteps, setCompletedSteps] = useState<string[]>([]);

  const nextStep = () => {
    setCurrentStep((prev) => prev + 1);
  };

  const completeStep = (stepId: string) => {
    setCompletedSteps((prev) => [...prev, stepId]);
    trackOnboardingStep(stepId);
  };

  return (
    <OnboardingContext.Provider value={{ currentStep, nextStep, completeStep }}>
      {children}
    </OnboardingContext.Provider>
  );
};
```

## For AI Agents

When implementing onboarding:
- Use React Context for onboarding state management
- Break onboarding into small, focused steps
- Allow users to skip non-essential steps
- Provide clear progress indicators
- Track onboarding completion and drop-off points
- Personalize onboarding based on user role/use case
- Use tooltips/tours for feature introduction
- Celebrate first success (confetti, message)
- Save progress so users can resume later
- Show feature discovery for returning users
- Use analytics to measure onboarding effectiveness
- Test onboarding flow with real users
- Iterate based on metrics and feedback

