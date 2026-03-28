# FrontWork Component Library

## Setup

```bash
npm install clsx tailwind-merge lucide-react
```

Ensure your `tailwind.config.js` content array includes:
```js
content: ["./src/**/*.{ts,tsx}"]
```

---

## `src/utils/cn.ts`

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

---

## Button

### `src/components/Button/Button.tsx`

```tsx
import React from "react";
import { cn } from "../../utils/cn";

export type ButtonVariant = "primary" | "secondary" | "danger" | "ghost" | "outline";
export type ButtonSize = "sm" | "md" | "lg";

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  loading?: boolean;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
  fullWidth?: boolean;
}

const variants: Record<ButtonVariant, string> = {
  primary:   "bg-indigo-600 text-white border border-transparent hover:bg-indigo-700 active:bg-indigo-800 focus-visible:ring-indigo-500",
  secondary: "bg-white text-gray-700 border border-gray-300 hover:bg-gray-50 active:bg-gray-100 focus-visible:ring-gray-400",
  danger:    "bg-red-600 text-white border border-transparent hover:bg-red-700 active:bg-red-800 focus-visible:ring-red-500",
  ghost:     "bg-transparent text-gray-600 border border-transparent hover:bg-gray-100 active:bg-gray-200 focus-visible:ring-gray-400",
  outline:   "bg-transparent text-indigo-600 border border-indigo-600 hover:bg-indigo-50 active:bg-indigo-100 focus-visible:ring-indigo-400",
};

const sizes: Record<ButtonSize, string> = {
  sm: "h-8  px-3  text-xs  gap-1.5 rounded-md",
  md: "h-10 px-4  text-sm  gap-2   rounded-lg",
  lg: "h-12 px-5  text-base gap-2  rounded-lg",
};

const Spinner = ({ className }: { className?: string }) => (
  <svg className={cn("animate-spin", className)} viewBox="0 0 24 24" fill="none" aria-hidden="true">
    <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4" />
    <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" />
  </svg>
);

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  (
    {
      variant = "primary",
      size = "md",
      loading = false,
      leftIcon,
      rightIcon,
      fullWidth = false,
      disabled,
      children,
      className,
      ...props
    },
    ref
  ) => (
    <button
      ref={ref}
      disabled={disabled || loading}
      className={cn(
        "inline-flex items-center justify-center font-medium transition-colors duration-150",
        "focus:outline-none focus-visible:ring-2 focus-visible:ring-offset-2",
        "disabled:opacity-50 disabled:cursor-not-allowed",
        variants[variant],
        sizes[size],
        fullWidth && "w-full",
        className
      )}
      {...props}
    >
      {loading ? (
        <Spinner className={size === "sm" ? "h-3 w-3" : "h-4 w-4"} />
      ) : (
        leftIcon && <span className="shrink-0">{leftIcon}</span>
      )}
      <span>{children}</span>
      {!loading && rightIcon && <span className="shrink-0">{rightIcon}</span>}
    </button>
  )
);

Button.displayName = "Button";
```

### `src/components/Button/Button.stories.tsx`

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { ArrowRight, Download, Trash2 } from "lucide-react";
import { Button } from "./Button";

const meta: Meta<typeof Button> = {
  title: "Components/Button",
  component: Button,
  tags: ["autodocs"],
  parameters: { layout: "centered" },
  argTypes: {
    variant:   { control: "select", options: ["primary", "secondary", "danger", "ghost", "outline"] },
    size:      { control: "select", options: ["sm", "md", "lg"] },
    loading:   { control: "boolean" },
    disabled:  { control: "boolean" },
    fullWidth: { control: "boolean" },
    children:  { control: "text" },
  },
};
export default meta;
type Story = StoryObj<typeof Button>;

export const Playground: Story = {
  args: { variant: "primary", size: "md", children: "Click me" },
};

export const Variants: Story = {
  render: () => (
    <div className="flex flex-wrap gap-3 items-center">
      <Button variant="primary">Primary</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="danger">Danger</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="outline">Outline</Button>
    </div>
  ),
};

export const Sizes: Story = {
  render: () => (
    <div className="flex gap-3 items-center">
      <Button size="sm">Small</Button>
      <Button size="md">Medium</Button>
      <Button size="lg">Large</Button>
    </div>
  ),
};

export const WithIcons: Story = {
  render: () => (
    <div className="flex flex-wrap gap-3 items-center">
      <Button leftIcon={<Download size={16} />}>Download</Button>
      <Button rightIcon={<ArrowRight size={16} />}>Continue</Button>
      <Button variant="danger" leftIcon={<Trash2 size={16} />}>Delete</Button>
    </div>
  ),
};

export const States: Story = {
  render: () => (
    <div className="flex flex-wrap gap-3 items-center">
      <Button loading>Saving…</Button>
      <Button disabled>Disabled</Button>
      <Button fullWidth>Full Width</Button>
    </div>
  ),
};
```

---

## Input

### `src/components/Input/Input.tsx`

```tsx
import React, { useId, useState } from "react";
import { Eye, EyeOff } from "lucide-react";
import { cn } from "../../utils/cn";

export type InputSize = "sm" | "md" | "lg";

export interface InputProps extends Omit<React.InputHTMLAttributes<HTMLInputElement>, "size"> {
  label?: string;
  hint?: string;
  error?: string;
  size?: InputSize;
  prefixIcon?: React.ReactNode;
  suffixIcon?: React.ReactNode;
  inputClassName?: string;
}

export interface TextareaProps extends React.TextareaHTMLAttributes<HTMLTextAreaElement> {
  label?: string;
  hint?: string;
  error?: string;
}

const inputSizes: Record<InputSize, string> = {
  sm: "h-8  px-3 text-xs",
  md: "h-10 px-3 text-sm",
  lg: "h-12 px-4 text-base",
};

export const Input = React.forwardRef<HTMLInputElement, InputProps>(
  (
    {
      label,
      hint,
      error,
      size = "md",
      prefixIcon,
      suffixIcon,
      type = "text",
      required,
      disabled,
      id: idProp,
      className,
      inputClassName,
      ...props
    },
    ref
  ) => {
    const autoId = useId();
    const id = idProp ?? autoId;
    const [showPassword, setShowPassword] = useState(false);
    const isPassword = type === "password";
    const resolvedType = isPassword ? (showPassword ? "text" : "password") : type;

    return (
      <div className={cn("flex flex-col gap-1", className)}>
        {label && (
          <label htmlFor={id} className="text-sm font-medium text-gray-700 select-none">
            {label}
            {required && <span className="text-red-500 ml-0.5">*</span>}
          </label>
        )}

        <div className="relative flex items-center">
          {prefixIcon && (
            <span className="absolute left-3 text-gray-400 pointer-events-none flex items-center">
              {prefixIcon}
            </span>
          )}

          <input
            ref={ref}
            id={id}
            type={resolvedType}
            disabled={disabled}
            className={cn(
              "w-full rounded-lg border bg-white text-gray-900 outline-none transition",
              "placeholder:text-gray-400",
              "focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500",
              "disabled:bg-gray-50 disabled:text-gray-400 disabled:cursor-not-allowed",
              error
                ? "border-red-400 focus:ring-red-300 focus:border-red-400"
                : "border-gray-300",
              inputSizes[size],
              prefixIcon && "pl-9",
              (suffixIcon || isPassword) && "pr-9",
              inputClassName
            )}
            {...props}
          />

          {isPassword ? (
            <button
              type="button"
              tabIndex={-1}
              onClick={() => setShowPassword((v) => !v)}
              className="absolute right-3 text-gray-400 hover:text-gray-600 transition flex items-center"
              aria-label={showPassword ? "Hide password" : "Show password"}
            >
              {showPassword ? <EyeOff size={16} /> : <Eye size={16} />}
            </button>
          ) : (
            suffixIcon && (
              <span className="absolute right-3 text-gray-400 pointer-events-none flex items-center">
                {suffixIcon}
              </span>
            )
          )}
        </div>

        {(error || hint) && (
          <p className={cn("text-xs", error ? "text-red-500" : "text-gray-500")}>
            {error ?? hint}
          </p>
        )}
      </div>
    );
  }
);
Input.displayName = "Input";

export const Textarea = React.forwardRef<HTMLTextAreaElement, TextareaProps>(
  ({ label, hint, error, required, id: idProp, className, ...props }, ref) => {
    const autoId = useId();
    const id = idProp ?? autoId;

    return (
      <div className={cn("flex flex-col gap-1", className)}>
        {label && (
          <label htmlFor={id} className="text-sm font-medium text-gray-700 select-none">
            {label}
            {required && <span className="text-red-500 ml-0.5">*</span>}
          </label>
        )}
        <textarea
          ref={ref}
          id={id}
          rows={4}
          className={cn(
            "w-full rounded-lg border bg-white px-3 py-2 text-sm text-gray-900 outline-none transition",
            "placeholder:text-gray-400 resize-y",
            "focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500",
            "disabled:bg-gray-50 disabled:text-gray-400 disabled:cursor-not-allowed",
            error ? "border-red-400 focus:ring-red-300 focus:border-red-400" : "border-gray-300"
          )}
          {...props}
        />
        {(error || hint) && (
          <p className={cn("text-xs", error ? "text-red-500" : "text-gray-500")}>
            {error ?? hint}
          </p>
        )}
      </div>
    );
  }
);
Textarea.displayName = "Textarea";
```

### `src/components/Input/Input.stories.tsx`

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Lock, Mail, Search } from "lucide-react";
import { Input, Textarea } from "./Input";

const meta: Meta<typeof Input> = {
  title: "Components/Input",
  component: Input,
  tags: ["autodocs"],
  parameters: { layout: "centered" },
  decorators: [(Story) => <div className="w-80"><Story /></div>],
  argTypes: {
    size:     { control: "select", options: ["sm", "md", "lg"] },
    disabled: { control: "boolean" },
    required: { control: "boolean" },
    error:    { control: "text" },
    hint:     { control: "text" },
    label:    { control: "text" },
  },
};
export default meta;
type Story = StoryObj<typeof Input>;

export const Playground: Story = {
  args: {
    label: "Email address",
    placeholder: "you@example.com",
    hint: "We'll never share your email.",
  },
};

export const Sizes: Story = {
  render: () => (
    <div className="flex flex-col gap-4 w-80">
      <Input size="sm" placeholder="Small"  label="Small"  />
      <Input size="md" placeholder="Medium" label="Medium" />
      <Input size="lg" placeholder="Large"  label="Large"  />
    </div>
  ),
};

export const WithIcons: Story = {
  render: () => (
    <div className="flex flex-col gap-4 w-80">
      <Input label="Email"  prefixIcon={<Mail   size={16} />} placeholder="you@example.com" />
      <Input label="Search" prefixIcon={<Search size={16} />} placeholder="Search anything…"  />
    </div>
  ),
};

export const Password: Story = {
  render: () => (
    <div className="w-80">
      <Input
        type="password"
        label="Password"
        prefixIcon={<Lock size={16} />}
        placeholder="Enter your password"
        hint="Must be at least 8 characters."
        required
      />
    </div>
  ),
};

export const States: Story = {
  render: () => (
    <div className="flex flex-col gap-4 w-80">
      <Input label="Error"    error="This field is required."        placeholder="Enter value"    />
      <Input label="Disabled" disabled value="Disabled input"                                    />
      <Input label="Required" required  placeholder="Cannot be blank" hint="This field is required." />
    </div>
  ),
};

export const TextareaStory: Story = {
  name: "Textarea",
  render: () => (
    <div className="w-80">
      <Textarea
        label="Message"
        placeholder="Write your message here…"
        hint="Up to 500 characters."
        required
      />
    </div>
  ),
};
```

---

## Navbar

### `src/components/Navbar/Navbar.tsx`

```tsx
import React, { useState } from "react";
import { Menu, X } from "lucide-react";
import { cn } from "../../utils/cn";

export interface NavLink {
  label: string;
  href: string;
  active?: boolean;
}

export interface NavbarProps {
  logo?: React.ReactNode;
  links?: NavLink[];
  actions?: React.ReactNode;
  sticky?: boolean;
  className?: string;
}

export const Navbar: React.FC<NavbarProps> = ({
  logo,
  links = [],
  actions,
  sticky = false,
  className,
}) => {
  const [open, setOpen] = useState(false);

  return (
    <nav
      className={cn(
        "w-full bg-white border-b border-gray-200 z-40",
        sticky && "sticky top-0",
        className
      )}
    >
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex items-center justify-between h-16">
          {/* Logo */}
          <div className="shrink-0">{logo}</div>

          {/* Desktop links */}
          <div className="hidden md:flex items-center gap-1">
            {links.map((link) => (
              <a
                key={link.href}
                href={link.href}
                className={cn(
                  "px-3 py-2 rounded-md text-sm font-medium transition-colors",
                  link.active
                    ? "text-indigo-600 bg-indigo-50"
                    : "text-gray-600 hover:text-gray-900 hover:bg-gray-100"
                )}
              >
                {link.label}
              </a>
            ))}
          </div>

          {/* Desktop actions */}
          <div className="hidden md:flex items-center gap-2">{actions}</div>

          {/* Mobile toggle */}
          <button
            className="md:hidden p-2 rounded-md text-gray-500 hover:text-gray-800 hover:bg-gray-100 transition"
            onClick={() => setOpen((v) => !v)}
            aria-label="Toggle navigation"
            aria-expanded={open}
          >
            {open ? <X size={20} /> : <Menu size={20} />}
          </button>
        </div>
      </div>

      {/* Mobile menu */}
      {open && (
        <div className="md:hidden border-t border-gray-100 px-4 py-3 space-y-1">
          {links.map((link) => (
            <a
              key={link.href}
              href={link.href}
              onClick={() => setOpen(false)}
              className={cn(
                "block px-3 py-2 rounded-md text-sm font-medium transition-colors",
                link.active
                  ? "text-indigo-600 bg-indigo-50"
                  : "text-gray-600 hover:text-gray-900 hover:bg-gray-100"
              )}
            >
              {link.label}
            </a>
          ))}
          {actions && (
            <div className="pt-2 border-t border-gray-100 flex flex-col gap-2">
              {actions}
            </div>
          )}
        </div>
      )}
    </nav>
  );
};
```

### `src/components/Navbar/Navbar.stories.tsx`

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Button } from "../Button/Button";
import { Navbar } from "./Navbar";

const meta: Meta<typeof Navbar> = {
  title: "Components/Navbar",
  component: Navbar,
  tags: ["autodocs"],
  parameters: { layout: "fullscreen" },
  argTypes: { sticky: { control: "boolean" } },
};
export default meta;
type Story = StoryObj<typeof Navbar>;

const links = [
  { label: "Home",     href: "#", active: true },
  { label: "Features", href: "#" },
  { label: "Pricing",  href: "#" },
  { label: "About",    href: "#" },
];

const Logo = () => (
  <span className="text-xl font-bold text-indigo-600 tracking-tight">Acme</span>
);

export const Default: Story = {
  args: {
    logo: <Logo />,
    links,
    actions: (
      <>
        <Button variant="ghost"   size="sm">Sign in</Button>
        <Button variant="primary" size="sm">Get started</Button>
      </>
    ),
  },
};

export const LinksOnly: Story = {
  args: { logo: <Logo />, links },
};

export const LogoAndCTA: Story = {
  args: {
    logo: <Logo />,
    actions: <Button variant="primary" size="sm">Sign up free</Button>,
  },
};
```

---

## Card

### `src/components/Card/Card.tsx`

```tsx
import React from "react";
import { cn } from "../../utils/cn";

export type CardVariant = "default" | "outlined" | "elevated";

export interface CardProps {
  title?: React.ReactNode;
  subtitle?: React.ReactNode;
  image?: { src: string; alt: string };
  children?: React.ReactNode;
  footer?: React.ReactNode;
  actions?: React.ReactNode;
  variant?: CardVariant;
  hoverable?: boolean;
  onClick?: () => void;
  className?: string;
}

const variants: Record<CardVariant, string> = {
  default:  "bg-white border border-gray-200 shadow-sm",
  outlined: "bg-white border-2 border-gray-300",
  elevated: "bg-white border border-transparent shadow-lg",
};

export const Card: React.FC<CardProps> = ({
  title,
  subtitle,
  image,
  children,
  footer,
  actions,
  variant = "default",
  hoverable = false,
  onClick,
  className,
}) => (
  <div
    role={onClick ? "button" : undefined}
    tabIndex={onClick ? 0 : undefined}
    onClick={onClick}
    onKeyDown={onClick ? (e) => e.key === "Enter" && onClick() : undefined}
    className={cn(
      "rounded-xl overflow-hidden transition-all duration-200",
      variants[variant],
      hoverable && "hover:shadow-md hover:-translate-y-0.5",
      (hoverable || onClick) && "cursor-pointer",
      className
    )}
  >
    {image && (
      <img
        src={image.src}
        alt={image.alt}
        className="w-full h-48 object-cover"
      />
    )}

    <div className="p-5">
      {(title || subtitle) && (
        <div className="mb-3">
          {title    && <h3 className="text-base font-semibold text-gray-900 leading-snug">{title}</h3>}
          {subtitle && <p  className="text-sm text-gray-500 mt-0.5">{subtitle}</p>}
        </div>
      )}

      {children && (
        <div className="text-sm text-gray-600 leading-relaxed">{children}</div>
      )}

      {actions && <div className="mt-4 flex gap-2 flex-wrap">{actions}</div>}
    </div>

    {footer && (
      <div className="px-5 py-3 bg-gray-50 border-t border-gray-100 text-xs text-gray-500">
        {footer}
      </div>
    )}
  </div>
);
```

### `src/components/Card/Card.stories.tsx`

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Button } from "../Button/Button";
import { Card } from "./Card";

const meta: Meta<typeof Card> = {
  title: "Components/Card",
  component: Card,
  tags: ["autodocs"],
  parameters: { layout: "centered" },
  decorators: [(Story) => <div className="w-80"><Story /></div>],
  argTypes: {
    variant:   { control: "select", options: ["default", "outlined", "elevated"] },
    hoverable: { control: "boolean" },
  },
};
export default meta;
type Story = StoryObj<typeof Card>;

export const Playground: Story = {
  args: {
    title:    "Card Title",
    subtitle: "Optional subtitle",
    children: "This is the card body. Add any content or components here.",
    footer:   "Last updated 3 days ago",
    variant:  "default",
  },
};

export const WithImage: Story = {
  render: () => (
    <Card
      image={{ src: "https://picsum.photos/seed/storybook/400/200", alt: "Scenic view" }}
      title="Beautiful Scenery"
      subtitle="Photography · June 2024"
      footer="Shot on iPhone 15 Pro"
      actions={
        <>
          <Button size="sm">View</Button>
          <Button size="sm" variant="ghost">Share</Button>
        </>
      }
    >
      A stunning landscape captured in perfect golden-hour light.
    </Card>
  ),
};

export const Variants: Story = {
  render: () => (
    <div className="flex gap-4 flex-wrap items-start">
      {(["default", "outlined", "elevated"] as const).map((v) => (
        <div key={v} className="w-56">
          <Card
            variant={v}
            title={v.charAt(0).toUpperCase() + v.slice(1)}
            subtitle="Card variant"
          >
            Body content for the {v} card variant.
          </Card>
        </div>
      ))}
    </div>
  ),
};

export const Hoverable: Story = {
  render: () => (
    <Card
      hoverable
      variant="elevated"
      title="Hover me"
      subtitle="Interactive card"
    >
      This card lifts on hover — great for clickable items in a grid.
    </Card>
  ),
};
```

---

## Modal

### `src/components/Modal/Modal.tsx`

```tsx
import React, { useCallback, useEffect } from "react";
import { createPortal } from "react-dom";
import { X } from "lucide-react";
import { cn } from "../../utils/cn";

export type ModalSize = "sm" | "md" | "lg" | "xl" | "full";

export interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  title?: React.ReactNode;
  children?: React.ReactNode;
  footer?: React.ReactNode;
  size?: ModalSize;
  closeOnBackdrop?: boolean;
  showCloseButton?: boolean;
  className?: string;
}

const sizes: Record<ModalSize, string> = {
  sm:   "max-w-sm",
  md:   "max-w-lg",
  lg:   "max-w-2xl",
  xl:   "max-w-4xl",
  full: "max-w-full m-4",
};

export const Modal: React.FC<ModalProps> = ({
  isOpen,
  onClose,
  title,
  children,
  footer,
  size = "md",
  closeOnBackdrop = true,
  showCloseButton = true,
  className,
}) => {
  const handleKeyDown = useCallback(
    (e: KeyboardEvent) => { if (e.key === "Escape") onClose(); },
    [onClose]
  );

  useEffect(() => {
    if (!isOpen) return;
    document.addEventListener("keydown", handleKeyDown);
    document.body.style.overflow = "hidden";
    return () => {
      document.removeEventListener("keydown", handleKeyDown);
      document.body.style.overflow = "";
    };
  }, [isOpen, handleKeyDown]);

  if (!isOpen) return null;

  return createPortal(
    <div
      className="fixed inset-0 z-50 flex items-center justify-center p-4"
      role="dialog"
      aria-modal="true"
      aria-labelledby={title ? "modal-title" : undefined}
    >
      {/* Backdrop */}
      <div
        className="absolute inset-0 bg-black/50 backdrop-blur-sm"
        onClick={closeOnBackdrop ? onClose : undefined}
        aria-hidden="true"
      />

      {/* Panel */}
      <div
        className={cn(
          "relative w-full bg-white rounded-2xl shadow-2xl flex flex-col max-h-[90vh]",
          sizes[size],
          className
        )}
      >
        {/* Header */}
        {(title || showCloseButton) && (
          <div className="flex items-center justify-between px-6 py-4 border-b border-gray-100 shrink-0">
            {title && (
              <h2 id="modal-title" className="text-base font-semibold text-gray-900">
                {title}
              </h2>
            )}
            {showCloseButton && (
              <button
                onClick={onClose}
                className="ml-auto p-1.5 rounded-lg text-gray-400 hover:text-gray-600 hover:bg-gray-100 transition"
                aria-label="Close"
              >
                <X size={18} />
              </button>
            )}
          </div>
        )}

        {/* Body */}
        <div className="flex-1 overflow-y-auto px-6 py-5">{children}</div>

        {/* Footer */}
        {footer && (
          <div className="shrink-0 px-6 py-4 border-t border-gray-100 flex justify-end gap-2">
            {footer}
          </div>
        )}
      </div>
    </div>,
    document.body
  );
};
```

### `src/components/Modal/Modal.stories.tsx`

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { useState } from "react";
import { Button } from "../Button/Button";
import { Input } from "../Input/Input";
import { Modal, ModalSize } from "./Modal";

const meta: Meta<typeof Modal> = {
  title: "Components/Modal",
  component: Modal,
  tags: ["autodocs"],
  parameters: { layout: "centered" },
};
export default meta;
type Story = StoryObj<typeof Modal>;

/** Wrapper so stories can control open/close state */
const Demo = ({
  size = "md",
  title = "Modal title",
  children,
  noFooter = false,
}: {
  size?: ModalSize;
  title?: string;
  children?: React.ReactNode;
  noFooter?: boolean;
}) => {
  const [open, setOpen] = useState(false);
  return (
    <>
      <Button onClick={() => setOpen(true)}>Open {size} modal</Button>
      <Modal
        isOpen={open}
        onClose={() => setOpen(false)}
        title={title}
        size={size}
        footer={
          noFooter ? undefined : (
            <>
              <Button variant="secondary" onClick={() => setOpen(false)}>Cancel</Button>
              <Button onClick={() => setOpen(false)}>Confirm</Button>
            </>
          )
        }
      >
        {children ?? (
          <p className="text-sm text-gray-600">
            This is the modal body. Drop in any content — forms, media, or text.
          </p>
        )}
      </Modal>
    </>
  );
};

export const Default:  Story = { render: () => <Demo /> };
export const Small:    Story = { render: () => <Demo size="sm" title="Small modal"   /> };
export const Large:    Story = { render: () => <Demo size="lg" title="Large modal"   /> };
export const NoFooter: Story = { render: () => <Demo title="Info" noFooter           /> };

export const WithForm: Story = {
  render: () => (
    <Demo title="Edit profile" size="md">
      <div className="flex flex-col gap-4">
        <Input label="Full name"  placeholder="Jane Doe"           required />
        <Input label="Email"      placeholder="jane@example.com"   required />
        <Input label="Job title"  placeholder="Senior Engineer"             />
      </div>
    </Demo>
  ),
};

export const AllSizes: Story = {
  render: () => (
    <div className="flex gap-3 flex-wrap">
      {(["sm", "md", "lg", "xl"] as ModalSize[]).map((s) => (
        <Demo key={s} size={s} title={`${s.toUpperCase()} Modal`} />
      ))}
    </div>
  ),
};
```

---

## Table

### `src/components/Table/Table.tsx`

```tsx
import React, { useState } from "react";
import { ChevronDown, ChevronUp, ChevronsUpDown } from "lucide-react";
import { cn } from "../../utils/cn";

export type SortDir = "asc" | "desc" | null;

export interface TableColumn<T = any> {
  key: string;
  title: React.ReactNode;
  render?: (value: any, row: T, index: number) => React.ReactNode;
  sortable?: boolean;
  width?: string | number;
  align?: "left" | "center" | "right";
}

export interface PaginationConfig {
  page: number;
  pageSize: number;
  total: number;
  onChange: (page: number) => void;
}

export interface TableProps<T = any> {
  columns: TableColumn<T>[];
  data: T[];
  rowKey?: keyof T | ((row: T) => string);
  loading?: boolean;
  emptyText?: React.ReactNode;
  pagination?: PaginationConfig;
  onSort?: (key: string, dir: SortDir) => void;
  onRowClick?: (row: T) => void;
  selectedRows?: Set<string>;
  onSelectRows?: (keys: Set<string>) => void;
  className?: string;
}

// ─── Pagination button ────────────────────────────────────────────────────────
const PageBtn = ({
  children,
  active,
  disabled,
  onClick,
}: {
  children: React.ReactNode;
  active?: boolean;
  disabled?: boolean;
  onClick: () => void;
}) => (
  <button
    onClick={onClick}
    disabled={disabled}
    className={cn(
      "min-w-[32px] h-8 px-2 rounded-md text-sm font-medium transition-colors",
      active
        ? "bg-indigo-600 text-white"
        : "text-gray-600 hover:bg-gray-100 disabled:opacity-40 disabled:cursor-not-allowed"
    )}
  >
    {children}
  </button>
);

// ─── Table ────────────────────────────────────────────────────────────────────
export function Table<T extends Record<string, any>>({
  columns,
  data,
  rowKey = "id",
  loading = false,
  emptyText = "No data",
  pagination,
  onSort,
  onRowClick,
  selectedRows,
  onSelectRows,
  className,
}: TableProps<T>) {
  const [sort, setSort] = useState<{ key: string; dir: SortDir }>({ key: "", dir: null });

  const getKey = (row: T): string =>
    typeof rowKey === "function" ? rowKey(row) : String(row[rowKey]);

  const handleSort = (col: TableColumn<T>) => {
    if (!col.sortable) return;
    const dir: SortDir =
      sort.key !== col.key ? "asc"
      : sort.dir === "asc"  ? "desc"
      : sort.dir === "desc" ? null
      : "asc";
    const key = dir ? col.key : "";
    setSort({ key, dir });
    onSort?.(key, dir);
  };

  const selectable  = !!onSelectRows;
  const allSelected = selectable && data.length > 0 && data.every((r) => selectedRows?.has(getKey(r)));
  const someSelected = selectable && !allSelected && data.some((r) => selectedRows?.has(getKey(r)));
  const totalPages  = pagination ? Math.ceil(pagination.total / pagination.pageSize) : 1;

  const toggleAll = () => {
    if (!onSelectRows) return;
    onSelectRows(allSelected ? new Set() : new Set(data.map(getKey)));
  };

  const toggleRow = (key: string) => {
    if (!onSelectRows || !selectedRows) return;
    const next = new Set(selectedRows);
    next.has(key) ? next.delete(key) : next.add(key);
    onSelectRows(next);
  };

  // Compute compact page range: [1, …, page-1, page, page+1, …, last]
  const pageRange = Array.from({ length: totalPages }, (_, i) => i + 1)
    .filter((p) => p === 1 || p === totalPages || Math.abs(p - (pagination?.page ?? 1)) <= 1)
    .reduce<(number | "…")[]>((acc, p, i, arr) => {
      if (i > 0 && (p as number) - (arr[i - 1] as number) > 1) acc.push("…");
      acc.push(p);
      return acc;
    }, []);

  return (
    <div className={cn("w-full", className)}>
      <div className="rounded-xl border border-gray-200 overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            {/* Head */}
            <thead className="bg-gray-50 border-b border-gray-200">
              <tr>
                {selectable && (
                  <th className="w-10 px-4 py-3">
                    <input
                      type="checkbox"
                      checked={allSelected}
                      ref={(el) => { if (el) el.indeterminate = someSelected; }}
                      onChange={toggleAll}
                      className="h-4 w-4 rounded border-gray-300 text-indigo-600 focus:ring-indigo-500"
                    />
                  </th>
                )}
                {columns.map((col) => (
                  <th
                    key={col.key}
                    style={{ width: col.width }}
                    onClick={() => handleSort(col)}
                    className={cn(
                      "px-4 py-3 font-semibold text-gray-600 text-left select-none whitespace-nowrap",
                      col.sortable && "cursor-pointer hover:text-gray-900",
                      col.align === "center" && "text-center",
                      col.align === "right"  && "text-right"
                    )}
                  >
                    <span className={cn("inline-flex items-center gap-1",
                      col.align === "center" && "justify-center",
                      col.align === "right"  && "justify-end w-full"
                    )}>
                      {col.title}
                      {col.sortable && (
                        <span className="text-gray-400 shrink-0">
                          {sort.key === col.key && sort.dir === "asc"  ? <ChevronUp   size={14} /> :
                           sort.key === col.key && sort.dir === "desc" ? <ChevronDown size={14} /> :
                           <ChevronsUpDown size={14} />}
                        </span>
                      )}
                    </span>
                  </th>
                ))}
              </tr>
            </thead>

            {/* Body */}
            <tbody>
              {loading ? (
                Array.from({ length: 5 }).map((_, i) => (
                  <tr key={i} className="border-b border-gray-100">
                    {selectable && (
                      <td className="px-4 py-3">
                        <div className="h-4 w-4 bg-gray-200 rounded animate-pulse" />
                      </td>
                    )}
                    {columns.map((col) => (
                      <td key={col.key} className="px-4 py-3">
                        <div className={cn("h-4 bg-gray-200 rounded animate-pulse", i % 2 === 0 ? "w-3/4" : "w-1/2")} />
                      </td>
                    ))}
                  </tr>
                ))
              ) : data.length === 0 ? (
                <tr>
                  <td
                    colSpan={columns.length + (selectable ? 1 : 0)}
                    className="px-4 py-16 text-center text-gray-400 text-sm"
                  >
                    {emptyText}
                  </td>
                </tr>
              ) : (
                data.map((row, i) => {
                  const key      = getKey(row);
                  const selected = selectedRows?.has(key);
                  return (
                    <tr
                      key={key}
                      onClick={() => onRowClick?.(row)}
                      className={cn(
                        "border-b border-gray-100 last:border-0 transition-colors",
                        selected ? "bg-indigo-50 hover:bg-indigo-50" : "hover:bg-gray-50",
                        (onRowClick || selectable) && "cursor-pointer"
                      )}
                    >
                      {selectable && (
                        <td
                          className="px-4 py-3"
                          onClick={(e) => { e.stopPropagation(); toggleRow(key); }}
                        >
                          <input
                            type="checkbox"
                            checked={!!selected}
                            onChange={() => toggleRow(key)}
                            className="h-4 w-4 rounded border-gray-300 text-indigo-600 focus:ring-indigo-500"
                          />
                        </td>
                      )}
                      {columns.map((col) => (
                        <td
                          key={col.key}
                          className={cn(
                            "px-4 py-3 text-gray-700",
                            col.align === "center" && "text-center",
                            col.align === "right"  && "text-right"
                          )}
                        >
                          {col.render ? col.render(row[col.key], row, i) : row[col.key]}
                        </td>
                      ))}
                    </tr>
                  );
                })
              )}
            </tbody>
          </table>
        </div>

        {/* Pagination */}
        {pagination && (
          <div className="px-4 py-3 border-t border-gray-100 flex items-center justify-between text-sm text-gray-500">
            <span>
              {Math.min((pagination.page - 1) * pagination.pageSize + 1, pagination.total)}–
              {Math.min(pagination.page * pagination.pageSize, pagination.total)} of {pagination.total}
            </span>
            <div className="flex items-center gap-1">
              <PageBtn onClick={() => pagination.onChange(pagination.page - 1)} disabled={pagination.page <= 1}>‹</PageBtn>
              {pageRange.map((p, i) =>
                p === "…" ? (
                  <span key={`ellipsis-${i}`} className="px-1 text-gray-400">…</span>
                ) : (
                  <PageBtn
                    key={p}
                    active={p === pagination.page}
                    onClick={() => pagination.onChange(p as number)}
                  >
                    {p}
                  </PageBtn>
                )
              )}
              <PageBtn onClick={() => pagination.onChange(pagination.page + 1)} disabled={pagination.page >= totalPages}>›</PageBtn>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
```

### `src/components/Table/Table.stories.tsx`

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { useState } from "react";
import { Table, TableColumn } from "./Table";

const meta: Meta<typeof Table> = {
  title: "Components/Table",
  component: Table,
  tags: ["autodocs"],
  parameters: { layout: "padded" },
};
export default meta;
type Story = StoryObj<typeof Table>;

// ── Mock data ──────────────────────────────────────────────────────────────────
interface User {
  id: string;
  name: string;
  email: string;
  role: string;
  status: "active" | "inactive" | "pending";
  joined: string;
}

const STATUS_STYLES: Record<User["status"], string> = {
  active:   "bg-green-100 text-green-700",
  inactive: "bg-gray-100  text-gray-600",
  pending:  "bg-yellow-100 text-yellow-700",
};

const users: User[] = [
  { id: "1", name: "Alice Johnson",  email: "alice@example.com",  role: "Admin",    status: "active",   joined: "Jan 2024" },
  { id: "2", name: "Bob Martinez",   email: "bob@example.com",    role: "Editor",   status: "inactive", joined: "Feb 2024" },
  { id: "3", name: "Carol White",    email: "carol@example.com",  role: "Viewer",   status: "pending",  joined: "Mar 2024" },
  { id: "4", name: "David Kim",      email: "david@example.com",  role: "Editor",   status: "active",   joined: "Mar 2024" },
  { id: "5", name: "Eva Müller",     email: "eva@example.com",    role: "Admin",    status: "active",   joined: "Apr 2024" },
  { id: "6", name: "Frank Chen",     email: "frank@example.com",  role: "Viewer",   status: "inactive", joined: "May 2024" },
];

const columns: TableColumn<User>[] = [
  { key: "name",   title: "Name",   sortable: true },
  { key: "email",  title: "Email"  },
  { key: "role",   title: "Role",   sortable: true },
  {
    key: "status",
    title: "Status",
    render: (val: User["status"]) => (
      <span className={`inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium ${STATUS_STYLES[val]}`}>
        {val.charAt(0).toUpperCase() + val.slice(1)}
      </span>
    ),
  },
  { key: "joined", title: "Joined", sortable: true, align: "right" },
];

// ── Stories ───────────────────────────────────────────────────────────────────
export const Default: Story = {
  render: () => <Table columns={columns} data={users} />,
};

export const Loading: Story = {
  render: () => <Table columns={columns} data={[]} loading />,
};

export const Empty: Story = {
  render: () => (
    <Table columns={columns} data={[]} emptyText="No users found. Try adjusting your filters." />
  ),
};

export const WithPagination: Story = {
  render: () => {
    const PAGE_SIZE = 3;
    const [page, setPage] = useState(1);
    const slice = users.slice((page - 1) * PAGE_SIZE, page * PAGE_SIZE);
    return (
      <Table
        columns={columns}
        data={slice}
        pagination={{ page, pageSize: PAGE_SIZE, total: users.length, onChange: setPage }}
      />
    );
  },
};

export const WithSelection: Story = {
  render: () => {
    const [selected, setSelected] = useState<Set<string>>(new Set());
    return (
      <div className="space-y-3">
        <p className="text-sm text-gray-500">
          {selected.size > 0 ? `${selected.size} row(s) selected` : "Select rows below"}
        </p>
        <Table
          columns={columns}
          data={users}
          selectedRows={selected}
          onSelectRows={setSelected}
        />
      </div>
    );
  },
};

export const ClickableRows: Story = {
  render: () => {
    const [clicked, setClicked] = useState<string | null>(null);
    return (
      <div className="space-y-3">
        {clicked && <p className="text-sm text-indigo-600">Clicked: <strong>{clicked}</strong></p>}
        <Table
          columns={columns}
          data={users}
          onRowClick={(row) => setClicked(row.name)}
        />
      </div>
    );
  },
};
```
