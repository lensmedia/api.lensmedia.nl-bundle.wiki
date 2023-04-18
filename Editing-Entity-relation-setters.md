All relations should have a setters on both sides updating the other side. These are required to keep associations in check on both sides mainly due to https://symfony.com/doc/current/components/property_access.html#writing-to-array-properties in combination with the serializer component.

# Examples

## OneToOne (either side) - `User <> Personal`
```php
public function setPersonal(?Personal $personal): void
{
    if ($this->personal === $personal) {
        return;
    }
    
    $this->personal?->setUser(null); // remove existing inverse side association
    $personal?->setUser($this); // associate new inverse side with $this
    $this->personal = $personal; // set new owning side association
}
```

## ManyToOne - `Address <> Personal`
```php
public function setPersonal(?Personal $personal): void
{
    if ($this->personal === $personal) {
        return;
    }
    
    $this->personal?->removeAddress($this); // remove existing inverse side association
    $personal?->addAddress($this); // add $this to new inverse side
    $this->personal = $personal; // set new owning side association
}
```

## ManyToMany - `Personal <> Advertisement`
```php
public function addAdvertisement(Advertisement $advertisement): void
{
    if (!$this->advertisements->contains($advertisement)) {
        $this->advertisements->add($advertisement);
        $advertisement->addPersonal($this);
    }
}

public function removeAdvertisement(Advertisement $advertisement): void
{
    if ($this->advertisements->contains($advertisement)) {
        $this->advertisements->removeElement($advertisement);
        $advertisement->removePersonal($this);
    }
}
```

## OneToMany - `Personal <> ContactMethod`
```php
public function addContactMethod(ContactMethod $contactMethod): void
{
    if (!$this->contactMethods->contains($contactMethod)) {
        $this->contactMethods->add($contactMethod);
        $contactMethod->setPersonal($this);
    }
}

// Nullable
public function removeContactMethod(ContactMethod $contactMethod): void
{
    if ($this->contactMethods->contains($contactMethod)) {
        $this->contactMethods->removeElement($contactMethod);
        $contactMethod->setPersonal(null);
    }
}

// Non-nullable - The target class still needs to be marked for deletion in the `Manager`
public function removePaymentMethod(PaymentMethod $paymentMethod): void
{
    $this->paymentMethods->removeElement($paymentMethod);
}
```

## ManyToMany (self referencing) - `Company <> Company`
```php
public function setParent(?Company $parent): void
{
    if ($this->parent === $parent) {
        return;
    }
    
    $this->parent?->removeChild($this);
    $parent?->addChild($this);
    $this->parent = $parent;
}

public function addChild(Company $child): void
{
    if (!$this->children->contains($child)) {
        $this->children->add($child);
        $child->setParent($this);
    }
}

public function removeChild(Company $child): void
{
    if ($this->children->contains($child)) {
        $this->children->removeElement($child);
        $child->setParent(null);
    }
}
```

## ManyToMany (extra join table, many-to-one <> one-to-many) - `Personal <> Employee <> Company`
## UNTESTED EXPECTED NOT WORK PROPERLY
```php
public function addCompany(Employee $employee): void
{
    if (!$this->companies->contains($employee)) {
        $this->companies->add($employee);
        $employee->personal = $this;
        $employee->company?->addEmployee($employee);
    }
}

// Note that the Employee class still needs to be marked for deletion in the `Manager`
public function removeCompany(Employee $employee): void
{
    if ($this->companies->contains($employee)) {
        $this->companies->removeElement($employee);
        $employee->company?->removeEmployee($employee);
    }
}
```

## Join Table (many-to-one <join-table> one-to-many) - `Personal <Employee> Company`
```php
public function setPersonal(Personal $personal): void
{
    if (!isset($this->personal) || (isset($this->personal) && $this->personal !== $personal)) {
        if (!empty($this->personal)) {
            $this->personal->removeCompany($this);
        }

        $personal->addCompany($this);
        $this->personal = $personal;
    }
}

public function setCompany(Company $company): void
{
    if (!isset($this->company) || (isset($this->company) && $this->company !== $company)) {
        if (!empty($this->company)) {
            $this->company->removeEmployee($this);
        }

        $company->addEmployee($this);
        $this->company = $company;
    }
}
```