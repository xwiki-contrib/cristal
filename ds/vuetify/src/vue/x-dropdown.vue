<!--
  See the LICENSE file distributed with this work for additional
  information regarding copyright ownership.

  This is free software; you can redistribute it and/or modify it
  under the terms of the GNU Lesser General Public License as
  published by the Free Software Foundation; either version 2.1 of
  the License, or (at your option) any later version.

  This software is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
  Lesser General Public License for more details.

  You should have received a copy of the GNU Lesser General Public
  License along with this software; if not, write to the Free
  Software Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA
  02110-1301 USA, or see the FSF site: http://www.fsf.org.
-->
<script lang="ts" setup>
import XBtn from "./x-btn.vue";
import type { DropdownProps } from "@xwiki/platform-dsapi";

defineProps<DropdownProps>();
</script>
<template>
  <!-- v-menu needs to be attached inside Cristal DOM to fix its z-index.
       The z-index must be a number, equal to --cr-z-index-dropdown: Vuetify stacks the overlays opened from the
       dropdown above it, which fails with a non-numeric value. -->
  <v-menu :close-on-content-click="false" attach="#xwCristalApp" :z-index="900">
    <template #activator="{ props }">
      <!-- @vue-expect-error click is not part of the API. We need to improve
      Abstract Components type declaration to support generic html elements
      properties. -->
      <x-btn v-bind="btnProps" :disabled="disabled" @click="props.onClick">
        <slot name="activator"></slot>
      </x-btn>
    </template>
    <slot></slot>
  </v-menu>
</template>
