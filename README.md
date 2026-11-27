# critical-ops-dump-1.90.1.f3454
critical ops offset 1.90.1.f3454
namespace offsets {

namespace PlayerBase {
    inline constexpr uintptr_t hp_stream           = 0x2C;
    inline constexpr uintptr_t max_hp_stream       = 0x38;
    inline constexpr uintptr_t grounded_stream     = 0x44;
    inline constexpr uintptr_t aiming_stream       = 0x50;
    inline constexpr uintptr_t session_ref         = 0x60;
    inline constexpr uintptr_t physics_controller  = 0x68;
    inline constexpr uintptr_t component           = 0x70;
    inline constexpr uintptr_t rigidbody           = 0x90;
    inline constexpr uintptr_t weapon_component    = 0xA0;
    inline constexpr uintptr_t team_id             = 0xB8;
    inline constexpr uintptr_t head_transform      = 0xD0;
    inline constexpr uintptr_t aim_transform       = 0xD8;
    inline constexpr uintptr_t root_transform      = 0xE0;
    inline constexpr uintptr_t weapon_ref          = 0x120;
    inline constexpr uintptr_t capsule_collider    = 0x128;
    inline constexpr uintptr_t health_data         = 0x138;
    inline constexpr uintptr_t skinned_mesh        = 0x168;
    inline constexpr uintptr_t camera_pivot        = 0x170;
}

namespace HealthData {
    inline constexpr uintptr_t player_id           = 0x30;
    inline constexpr uintptr_t current_hp          = 0x34;
    inline constexpr uintptr_t max_hp              = 0x38;
    inline constexpr uintptr_t armor_current       = 0x48;
    inline constexpr uintptr_t armor_max           = 0x4C;
    inline constexpr uintptr_t kills               = 0x54;
    inline constexpr uintptr_t is_dead             = 0x68;
    inline constexpr uintptr_t team_data           = 0x70;
} 

namespace Lists {
    inline constexpr uintptr_t local_player_list   = 0x1E0;
    inline constexpr uintptr_t player_array_1      = 0x10;
    inline constexpr uintptr_t player_array_2      = 0x20;
